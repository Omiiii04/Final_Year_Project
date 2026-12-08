# Software Design Document (SDD) — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/SDD.md`)
**Related:** [SRS](SRS.md) · [Architecture](Architecture.md) · [Runtime Governance](Runtime_Agent_Governance.md) · [Decision Log](Architecture_Decision_Log.md)

---

## 1. Repository & package layout (monorepo)

```text
apps/
  desktop/               # Electron main + React/TS renderer (Shell)
    src/main/            # window mgmt, Core supervisor, IPC bridge
    src/preload/         # contextBridge API (typed, allow-listed)
    src/renderer/        # React UI
services/
  core/                  # Python sidecar (Core)
    core/auth/ core/vault/ core/mcp/ core/policy/
    core/agent/ core/a2a/ core/audit/ core/api/ core/config/
  backend/               # FastAPI backend (Enterprise only)
packages/
  protocol/              # shared JSON Schemas: Core API, events, error codes
tests/
  fixtures/security-lab/ # deliberately unsafe servers used by tests and demos
infra/
  compose/               # docker-compose.yml, keycloak realm export
  terraform/             # optional AWS profile
docs/specs/              # pinned MCP / A2A / RFC snapshots
Documentations/          # Docs V1 (history), Docs V2 (current)
AGENTS.md  CLAUDE.md  .github/
```

## 2. Process design

| Process | Tech | Lifetime | Notes |
| --- | --- | --- | --- |
| Electron main | Node.js | App lifetime | Spawns Core, supervises, restarts on crash (NFR-303) |
| Renderer | React + TS | Window | Sandboxed; no Node; talks only via `contextBridge` |
| Core | Python 3.11+ asyncio | App lifetime (child of main) | Owns all secrets and network |
| MCP STDIO servers | Any | Per server | Children of Core |
| Backend | FastAPI | Server | Enterprise only |

**Core start-up:** main generates a random 256-bit token → starts Core with the token via an inherited pipe/env that is removed after read → Core opens a Unix domain socket (`$XDG_RUNTIME_DIR/…`, `~/Library/…`) or Windows named pipe with owner-only ACL → main connects and authenticates with the token → Core reports `ready`.

## 3. Core API (Shell ↔ Core, INT-07)

JSON-RPC 2.0 over the local socket/pipe. Schemas live in `packages/protocol`. **No method ever returns a secret.**

| Method | Purpose | Notes |
| --- | --- | --- |
| `profile.get / profile.switch` | Guest/Enterprise state | Switch to Enterprise triggers OIDC flow |
| `server.add / list / remove / update` | Manage MCP server entries | Validates STDIO command (SEC-RULE-05) |
| `server.connect / disconnect` | Lifecycle | Emits `server.state` events |
| `auth.begin / auth.status / auth.revoke` | OAuth flows | Returns `{state, authorizationUrl}`; Core opens browser |
| `tools.list / tools.get` | Registry view | Includes status `VALID/SUSPECT_SCHEMA/BLOCKED` and hash |
| `tools.setPolicy` | Execution policy | `ALWAYS_ALLOW / REQUIRE_CONFIRMATION / DENY` |
| `tools.review` | Approve/reject a suspect schema | Human decision, audited |
| `agent.run / agent.cancel` | Run a task | Streams events |
| `approval.respond` | Answer a `ConfirmationRequest` | Bound to request id + argument hash |
| `inspector.subscribe` | Redacted protocol frames | Redaction applied in Core |
| `a2a.discover / a2a.delegate` | Phase 2 | |
| `audit.list / audit.verify` | View / verify hash chain | |
| `vault.status / vault.unlock / vault.lock` | Fallback vault | |

**Events (Core → Shell):** `server.state`, `approval.request`, `inspector.frame`, `agent.step`, `agent.result`, `security.alert`.

## 4. Module designs

### 4.1 `core/auth` — AuthManager

```python
class AuthManager:
    async def discover_prm(self, server_url: str, www_authenticate: str | None) -> ProtectedResourceMetadata: ...
    async def discover_as_metadata(self, issuer_or_url: str) -> ASMetadata: ...      # RFC 8414 / OIDC
    def verify_pkce_support(self, md: ASMetadata) -> None: ...                       # raises SEC_ERR_PKCE_UNSUPPORTED
    async def resolve_client(self, md: ASMetadata, server: ServerEntry) -> ClientIdentity: ...  # CIMD > pre-registered > DCR
    def new_pkce_pair(self) -> PkcePair: ...                                         # S256, 43-128 char verifier
    async def begin(self, server: ServerEntry) -> AuthAttempt: ...                   # builds URL incl. resource, state
    async def complete(self, attempt: AuthAttempt, callback: CallbackParams) -> TokenAlias: ...  # state, iss, code exchange, audience
    async def refresh(self, alias: TokenAlias) -> TokenAlias: ...
    def enforce_audience(self, token: TokenClaims, server: ServerEntry) -> None: ... # SEC_ERR_AUDIENCE_MISMATCH
```

Design rules:
- **SSRF guard** (`core/net/guard.py`) wraps every discovered-URL fetch: scheme HTTPS, resolve DNS then check the IP is public (re-check after redirects, defeat DNS rebinding by connecting to the validated IP), response-size and redirect limits, explicit user allow-list for localhost development.
- A single-use **loopback callback** server on `127.0.0.1:<ephemeral>`; accepts one request with matching `state`, then closes.
- If the access token is opaque, audience is checked through the server's token response (`resource`) and, where available, introspection; if it is a JWT, `aud`/`iss`/`exp` are validated.
- Concurrent refreshes for the same alias are serialised (single-flight).

### 4.2 `core/vault` — SecureKeyringVault

```python
class Vault(Protocol):
    async def put(self, kind: SecretKind, owner: str, value: bytes) -> SecretAlias: ...
    async def get(self, alias: SecretAlias) -> SecretBytes: ...   # in-process only; never serialised to the Shell
    async def delete(self, alias: SecretAlias) -> None: ...
    async def status(self) -> VaultStatus: ...                    # backend, locked/unlocked
```

- **Backends:** `OsKeyringVault` (Python `keyring`) preferred; `EncryptedFileVault` fallback.
- **Fallback crypto (ADR-007):**
  1. Passphrase → **Argon2id** (parameters stored with the DB header; target ≥ 64 MiB, t ≥ 3, p ≥ 1, tuned so unlock ≈ 0.5–1 s) → 32-byte master key.
  2. Master key opens the **SQLCipher** database (SQLCipher 4 page encryption is AES-256-CBC + HMAC; it is *not* GCM).
  3. Each secret value is additionally sealed with **AES-256-GCM**: random 96-bit nonce, associated data = `kind | owner | alias`, so rows cannot be swapped.
- No Python-level logging of secret values; `SecretBytes` has a redacting `__repr__`.
- Auto-lock after inactivity; unlock via Shell prompt (passphrase sent over the authenticated local channel, used once, never stored).
- C++ is **not** required (V1 listed it); revisit only if profiling shows a need.

### 4.3 `core/mcp` — MCPSessionEngine

```python
class McpConnection(Protocol):
    state: ConnectionState
    async def connect(self) -> None: ...
    async def list_tools(self) -> list[RawToolDef]: ...
    async def call_tool(self, name: str, args: dict, *, timeout: float) -> ToolResult: ...
    async def close(self) -> None: ...

class StdioConnection(McpConnection): ...            # SEC-RULE-05, crash recovery (FR-308)
class StreamableHttpConnection(McpConnection): ...   # 2026-07-28 baseline, version negotiation
class LegacySseConnection(McpConnection): ...        # opt-in only, flagged
```

- **Version negotiation:** try `server/discover`; on mismatch error (`-32022`) or unsupported, fall back to the newest mutually supported revision; record the negotiated version on the server entry.
- **Tool validation pipeline** (`core/mcp/validation.py`): JSON Schema validity → required types present → no executable-looking parameters → size caps (name, description, schema depth/size) → injection heuristics on descriptions (instruction-like text, hidden Unicode, "ignore previous…", URLs/exfil patterns) → canonicalise + SHA-256 → compare with stored hash → status `VALID` / `SUSPECT_SCHEMA` / `BLOCKED`. Heuristics are *signals*; unknown-but-clean schemas still default to `REQUIRE_CONFIRMATION`.
- **Namespacing:** registry key = `server_id::tool_name`; collisions flagged (FR-307).
- **Backoff:** `delay = min(cap, base * 2^n) * jitter(0.5–1.0)`; budget tuned so the first retry is ≤ 2 s (NFR-301).
- **STDIO supervisor:** restart ≤ 3 times with backoff, then `DEGRADED` (FR-308).

Connection state machine:

```mermaid
stateDiagram-v2
    [*] --> DISCONNECTED
    DISCONNECTED --> CONNECTING: connect
    CONNECTING --> AUTH_REQUIRED: 401
    AUTH_REQUIRED --> CONNECTING: token stored
    CONNECTING --> ACTIVE: tools listed
    ACTIVE --> EXPIRING: token near expiry
    EXPIRING --> ACTIVE: refreshed
    EXPIRING --> AUTH_REQUIRED: refresh failed
    ACTIVE --> RECONNECTING: transport lost
    RECONNECTING --> ACTIVE: recovered
    RECONNECTING --> DEGRADED: retries exhausted
    DEGRADED --> CONNECTING: manual retry
    ACTIVE --> DISCONNECTED: disconnect
```

### 4.4 `core/policy` — Policy Engine

```python
class PolicyEngine:
    async def authorize(self, call: ProposedCall, ctx: TaskContext) -> Decision: ...
    # Decision = Allow | Prompt(ConfirmationRequest) | Deny(code, reason)
```

Pipeline (fixed order, each stage can only make the decision *stricter*): registry status → argument schema validation → secret redaction → policy lookup (+ default rules) → rate/loop limits → approval (if `Prompt`) → audit. See [Runtime_Agent_Governance.md](Runtime_Agent_Governance.md). The agent engine holds **no reference** to `MCPSessionEngine`; the only path to a transport is `PolicyEngine`.

### 4.5 `core/agent` — AgentExecutionEngine

LangGraph `StateGraph` with nodes: `plan → propose_call → policy_gate → execute → observe → (loop|finish)`. Bounded by `max_steps`, `max_tool_calls`, per-call timeout, and loop detection (same call + same args repeated). Model access is behind an interface so tests use a deterministic fake LLM.

### 4.6 `core/a2a` — A2ABridge (Phase 2)

`AgentCardResolver` (fetch, schema-validate, signature-verify), `AttestationManager` (issue/verify short-lived tokens, e.g. signed JWT with `aud` = peer, `exp` ≤ 5 min, `jti` replay cache), `ContextIsolationBridge` (builds minimal payload; unit-tested to never include parent history or user identity).

### 4.7 `core/audit` — hash-chained audit log

Each entry: `seq`, `ts`, `actor`, `event`, `details` (redacted), `prev_hash`, `hash = SHA-256(prev_hash || canonical(entry))`. `audit.verify` recomputes the chain. Tamper → `security.alert`.

## 5. Data design

### 5.1 Local database (SQLCipher)

```sql
CREATE TABLE mcp_servers (
  server_id        TEXT PRIMARY KEY,           -- UUID
  server_name      TEXT NOT NULL,
  transport_type   TEXT NOT NULL CHECK (transport_type IN ('STDIO','STREAMABLE_HTTP','LEGACY_SSE')),
  endpoint_uri     TEXT,                       -- URL for remote
  command_path     TEXT, command_args TEXT,    -- STDIO (absolute path validated)
  auth_type        TEXT NOT NULL CHECK (auth_type IN ('NONE','OAUTH2_PKCE','API_KEY')),
  prm_metadata_uri TEXT,
  negotiated_proto TEXT,                       -- e.g. 2026-07-28
  is_active        INTEGER NOT NULL DEFAULT 1,
  created_at       TEXT NOT NULL
);

CREATE TABLE tool_registry (
  tool_key        TEXT PRIMARY KEY,            -- server_id::tool_name
  server_id       TEXT NOT NULL REFERENCES mcp_servers(server_id) ON DELETE CASCADE,
  tool_name       TEXT NOT NULL,
  schema_hash     TEXT NOT NULL,               -- SHA-256 hex of canonical definition
  status          TEXT NOT NULL CHECK (status IN ('VALID','SUSPECT_SCHEMA','BLOCKED')),
  approved_hash   TEXT,                        -- hash a human approved
  first_seen      TEXT NOT NULL,
  last_validated  TEXT NOT NULL
);

CREATE TABLE tool_permission_policies (
  policy_id         TEXT PRIMARY KEY,
  tool_key          TEXT NOT NULL REFERENCES tool_registry(tool_key) ON DELETE CASCADE,
  execution_policy  TEXT NOT NULL CHECK (execution_policy IN ('ALWAYS_ALLOW','REQUIRE_CONFIRMATION','DENY')),
  updated_at        TEXT NOT NULL
);

CREATE TABLE server_authorizations (           -- replaces V1 active_sessions (MCP 2026-07-28 has no protocol session)
  auth_id                 TEXT PRIMARY KEY,
  server_id               TEXT NOT NULL REFERENCES mcp_servers(server_id) ON DELETE CASCADE,
  issuer                  TEXT NOT NULL,
  resource                TEXT NOT NULL,       -- RFC 8707 audience
  access_token_alias      TEXT NOT NULL,       -- keyring/vault alias, never the token
  refresh_token_alias     TEXT,
  token_expires_at        TEXT,
  granted_scopes          TEXT
);

CREATE TABLE agent_cards (
  agent_id TEXT PRIMARY KEY, card_url TEXT NOT NULL, card_hash TEXT NOT NULL,
  verified INTEGER NOT NULL, verified_at TEXT, trust_level TEXT NOT NULL CHECK (trust_level IN ('VERIFIED','UNVERIFIED','BLOCKED'))
);

CREATE TABLE audit_log (
  seq INTEGER PRIMARY KEY AUTOINCREMENT, ts TEXT NOT NULL, actor TEXT NOT NULL,
  event TEXT NOT NULL, details TEXT NOT NULL, prev_hash TEXT NOT NULL, hash TEXT NOT NULL
);

CREATE TABLE preferences (key TEXT PRIMARY KEY, value TEXT NOT NULL);
```

### 5.2 Backend database (PostgreSQL, Enterprise only)

```sql
CREATE TABLE users    (user_id UUID PRIMARY KEY, idp_subject TEXT UNIQUE NOT NULL, created_at TIMESTAMPTZ NOT NULL);
CREATE TABLE devices  (device_id UUID PRIMARY KEY, user_id UUID REFERENCES users, name TEXT, public_key TEXT NOT NULL,
                       registered_at TIMESTAMPTZ NOT NULL, revoked_at TIMESTAMPTZ);
CREATE TABLE registry_entries (entry_id UUID PRIMARY KEY, user_id UUID REFERENCES users, server_name TEXT NOT NULL,
                       endpoint_uri TEXT, transport_type TEXT, auth_type TEXT, policy JSONB, version BIGINT NOT NULL);
CREATE TABLE synced_settings (user_id UUID REFERENCES users, key TEXT, value JSONB, version BIGINT NOT NULL, PRIMARY KEY (user_id, key));
CREATE TABLE audit_events (event_id UUID PRIMARY KEY, user_id UUID REFERENCES users, device_id UUID REFERENCES devices,
                       seq BIGINT NOT NULL, prev_hash TEXT NOT NULL, hash TEXT NOT NULL, payload JSONB NOT NULL, received_at TIMESTAMPTZ NOT NULL);
```

**Never present in any backend table or API:** access/refresh tokens, API keys, vault contents, passphrases.

Sync is last-writer-wins per key using `version` (optimistic concurrency); conflicts return `409` with the server version.

## 6. Backend design (FastAPI)

| Endpoint | Purpose |
| --- | --- |
| `GET /healthz` | Liveness |
| `POST /v1/devices` · `GET /v1/devices` · `DELETE /v1/devices/{id}` | Device registry |
| `GET/PUT /v1/registry` | Server-registry metadata |
| `GET/PUT /v1/settings/{key}` | Settings |
| `POST /v1/audit` | Opt-in audit upload (batch; chain verified server-side) |

- Dependencies: FastAPI, Pydantic v2, HTTPX, SQLAlchemy/asyncpg, `python-jose` or `authlib` for JWT validation (choice in ADR when implemented).
- All handlers `async`; Pydantic models forbid extra fields; every route requires validated OIDC bearer with `iss` and `aud` checks; row-level user isolation in every query.
- Container: multi-stage build, `python:3.11-slim`, non-root, read-only filesystem, CPU/memory limits, health check.

## 7. Shell design

- **Main process:** `CoreSupervisor` (spawn, token handoff, restart with backoff), `IpcBridge` (validated passthrough of allow-listed Core API calls), window policy (block navigation/new windows, deny permission requests).
- **Preload:** exposes a typed `window.api` generated from `packages/protocol` schemas; no generic `invoke(channel, …)`.
- **Renderer state:** React + a small store; subscribes to Core events; never stores secrets; redaction already applied by Core.
- **Packaging:** `electron-builder` for Windows/macOS/Linux; Electron Fuses set (`RunAsNode` off, etc.); code-signing documented as optional for the academic demo.

## 8. Error handling & recovery

| Condition | Handling |
| --- | --- |
| HTTP 401 on a known server | Try refresh → if it fails, `AUTH_REQUIRED` and prompt re-auth; never loop |
| HTTP 403 `insufficient_scope` | Step-up auth (FR-110) |
| Protocol mismatch (`-32022`) | Renegotiate version once, else mark server `INCOMPATIBLE` with a clear message |
| STDIO crash | Restart ≤ 3× with backoff, then `DEGRADED` |
| Transport drop | Backoff with jitter; recovery target 2 s |
| PKCE unsupported | `SEC_ERR_PKCE_UNSUPPORTED`, nothing stored |
| `iss`/audience mismatch | Abort flow, audit, `security.alert` |
| Tool schema changed | `ERR_SCHEMA_CHANGED`, `SUSPECT_SCHEMA`, blocked until `tools.review` |
| Vault locked | `ERR_VAULT_LOCKED`; Shell prompts unlock |
| Core crash | Shell restarts Core; in-flight tasks fail with explicit error; audit entry |

No silent exception suppression: every `except` either handles specifically or re-raises with context, and logs a structured event.

## 9. Configuration

Typed settings (Pydantic) loaded from defaults → user config file → environment; **secrets are never configuration** (only Vault aliases). Key settings: `agent.max_steps`, `agent.max_tool_calls`, `net.allow_localhost`, `vault.autolock_minutes`, `mcp.allow_legacy_sse`, `backend.enabled` (forced `false` in Guest).

## 10. Design-level security notes

- `PolicyEngine` and `core/vault` are **protected paths** (human review required, `AGENTS.md`).
- All cryptographic primitives come from audited libraries (`cryptography`, `argon2-cffi`, `sqlcipher3`/SQLCipher); no custom crypto.
- Constant-time comparison for tokens/state/hashes (`hmac.compare_digest`).
- Logs, inspector frames and crash reports pass through the same redaction filter.
