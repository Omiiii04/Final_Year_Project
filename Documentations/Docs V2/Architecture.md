# Architecture — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/Architectural_Blueprint.md`)
**Related:** [SRS](SRS.md) · [SDD](SDD.md) · [Threat Model](Threat_Model.md) · [Decision Log](Architecture_Decision_Log.md)

---

## 1. Principles

1. **Zero trust by default** — every MCP server, tool definition, tool output, peer agent and LLM output is untrusted until validated.
2. **Secrets never reach the UI** — the Shell holds aliases, not secrets.
3. **Enforcement in code** — the Policy Engine, not the prompt, gates every tool call.
4. **Host independence** — authorization and transport lifecycle do not depend on any host AI application.
5. **Strict protocol compliance** — OAuth 2.1 + PKCE (S256), RFC 8707 audience binding, RFC 9207 `iss` validation are mandatory.
6. **Container-first, free-tier-first** — everything runs from `docker compose` at zero cost; cloud is optional.
7. **Two identity axes** — Profile (Guest/Enterprise) is separate from per-server authorization.

## 2. System context

**On the user device (TB-1)**

```mermaid
flowchart LR
    SHELL["Shell<br/>Electron main<br/>+ React renderer"] -->|"Core API: JSON-RPC<br/>over socket or pipe"| CORE["Core<br/>Python sidecar"]
    CORE --> VAULT[("Vault<br/>OS keyring + SQLCipher fallback")]
    CORE -->|"STDIO"| LOCAL["Local MCP servers<br/>Spawned child processes"]

    classDef default fill:#263440,stroke:#8293a1,color:#f6f8fa
    classDef core fill:#164c4a,stroke:#75b4aa,color:#ffffff
    class CORE core
    linkStyle default stroke:#788a97,stroke-width:3px
```

**Network connections from the same Core process**

```mermaid
flowchart LR
    CORE["Core<br/>Python sidecar"]
    CORE --> RMCP["Remote MCP servers<br/>Streamable HTTP over HTTPS"]
    CORE --> AUTH["Authorization servers<br/>OAuth/OIDC over HTTPS"]
    CORE -.-> BACKEND["Enterprise backend<br/>FastAPI + PostgreSQL<br/>HTTPS (TLS 1.3)"]
    BACKEND --> KEYCLOAK["Keycloak<br/>OIDC"]
    CORE -.-> PEER["A2A peers (Phase 2)<br/>HTTPS"]

    classDef default fill:#263440,stroke:#8293a1,color:#f6f8fa
    classDef core fill:#164c4a,stroke:#75b4aa,color:#ffffff
    class CORE core
    linkStyle default stroke:#788a97,stroke-width:3px
```

## 3. Tiers (V1 four-tier model, updated)

| Tier | Components | Responsibility | Key controls |
| --- | --- | --- | --- |
| **T1 Shell** | Electron main, React/TS renderer | UI, approvals, inspector; launches and supervises Core | No secrets; contextIsolation, sandbox, strict CSP, IPC allow-list |
| **T2 Core** | AuthManager, SecureKeyringVault, MCPSessionEngine, PolicyEngine, AgentExecutionEngine, A2ABridge, AuditLog | Everything sensitive | Process isolation from the UI; per-launch IPC token; secret redaction |
| **T3 Backend** (Enterprise only) | FastAPI, PostgreSQL, Keycloak | Registry, settings sync, optional audit store | OIDC validation, TLS 1.3, per-user isolation |
| **T4 Tool mesh** | Local STDIO servers, remote MCP servers, A2A peers | Tool execution, peer agents | Audience binding, schema validation, attestation, sandboxing |

## 4. Process model & trust boundaries

```mermaid
flowchart TB
    UI["Renderer: React UI<br/>(sandboxed, no Node)"]
    BR["Electron main<br/>IPC bridge + Core supervisor"]
    subgraph C["Core (Python)"]
        API["Core API server"]
        POL["Policy Engine"]
        AUTH["AuthManager"]
        VAULT["Vault"]
        MCP["MCP Session Engine"]
        AG["Agent Engine (LangGraph)"]
        AUD["Audit log"]
    end
    UI -- "contextBridge: typed, allow-listed" --> BR
    BR -- "socket/pipe + token" --> API
    API --> POL
    AG --> POL
    POL --> MCP
    AUTH --> VAULT
    MCP --> AUTH
    POL --> AUD
    classDef default fill:#263440,stroke:#8293a1,color:#f6f8fa
    classDef policy fill:#164c4a,stroke:#75b4aa,color:#ffffff
    class POL policy
    style C fill:transparent,stroke:#8293a1,stroke-dasharray:5 4
    linkStyle default stroke:#788a97,stroke-width:3px
```

| Boundary | Crossing | Controls |
| --- | --- | --- |
| TB-1 Device ↔ network | Core → internet | TLS, SSRF guard, no token passthrough |
| TB-2 Renderer ↔ main | `contextBridge` | Typed allow-list, sender-frame check, schema-validated args |
| TB-3 Main ↔ Core | Unix socket / named pipe | Random per-launch token, peer credentials, no TCP port, no secrets in replies |
| TB-4 Core ↔ STDIO server | Child process pipes | Absolute path, no shell, scrubbed env, resource limits |
| TB-5 Core ↔ LLM | Prompt/response | Secret redaction, untrusted-output tagging, Policy Engine in front of every tool call |
| TB-6 Core ↔ backend | HTTPS | OIDC, TLS 1.3, settings-only payloads |
| TB-7 Core ↔ A2A peer | HTTPS | Agent Card validation, attestation, minimal context |

## 5. Module map (V1 → V2)

| V1 module | V2 module | Location | Change |
| --- | --- | --- | --- |
| SUB-01 AuthManager | `core/auth` | Core | + CIMD, `iss` check, audience binding, SSRF guard |
| SUB-02 SecureKeyringVault (Python, C++) | `core/vault` | Core | Python `keyring`; **no C++ needed**; corrected crypto design |
| SUB-03 MCPSessionEngine | `core/mcp` | Core | Streamable HTTP, `server/discover`, schema pinning |
| SUB-04 AgentExecutionEngine | `core/agent` | Core | Calls tools only via Policy Engine |
| SUB-05 A2ABridgeModule | `core/a2a` | Core | v1.0, minimal-context isolation |
| SUB-06 BackendAPIGateway | `services/backend` | Backend | Settings/registry only; Guest never calls it |
| — | `core/policy` **[new]** | Core | Deterministic tool-call gate |
| — | `core/audit` **[new]** | Core | Hash-chained audit log |
| — | `apps/desktop` **[new]** | Shell | Electron + React |
| — | `packages/protocol` **[new]** | Shared | Core API / event schemas |

## 6. Key flows

### 6.1 OAuth 2.1 + PKCE with discovery (MCP 2026-07-28 baseline)

```mermaid
sequenceDiagram
    autonumber
    participant UI as Shell
    participant C as Core
    participant S as MCP server
    participant A as Authorization server
    participant B as System browser
    UI->>C: connect(server)
    C->>S: request without token
    S-->>C: 401 + WWW-Authenticate resource_metadata
    C->>C: SSRF guard on discovered URL
    C->>S: GET Protected Resource Metadata (RFC 9728)
    S-->>C: PRM (resource, authorization_servers)
    C->>A: GET AS metadata (RFC 8414 / OIDC)
    A-->>C: metadata (issuer, endpoints, code_challenge_methods_supported)
    C->>C: verify metadata issuer matches discovery issuer
    C->>C: require S256 or abort with SEC_ERR_PKCE_UNSUPPORTED
    C->>C: client identity via CIMD, else pre-registered, else DCR (legacy)
    C->>C: generate verifier, S256 challenge, state
    C->>B: open authorization URL with resource, code_challenge, state
    B->>A: user logs in and consents
    A-->>B: redirect to loopback URI
    B->>C: loopback callback with code, state and optional iss
    C->>C: validate state
    C->>C: if iss is present, require issuer match or abort with SEC_ERR_ISS_MISMATCH
    C->>A: token request with code_verifier and resource
    A-->>C: access token (+ refresh token)
    C->>C: audience equals this server? else SEC_ERR_AUDIENCE_MISMATCH
    C->>C: store in Vault (keyring), keep alias only
    C->>S: retry with Bearer token
    S-->>C: success
    C-->>UI: server ACTIVE (alias, scopes, expiry)
```

### 6.2 Tool call through the Policy Engine

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent (LangGraph)
    participant P as Policy Engine
    participant UI as Shell (approval dialog)
    participant M as MCP Session Engine
    participant L as Audit log
    AG->>P: proposed call (server, tool, args)
    P->>P: tool in registry with status VALID?
    P->>P: args validate against schema?
    P->>P: secret scan and redact
    P->>P: policy = ALLOW, PROMPT or DENY
    opt PROMPT
        P->>UI: ConfirmationRequest (exact args)
        UI-->>P: approve or deny
    end
    P->>L: record decision
    alt allowed
        P->>M: execute with timeout
        M-->>P: result
        P->>P: size limit, injection scan, tag untrusted
        P-->>AG: sanitized result
    else denied
        P-->>AG: ERR_POLICY_DENIED or ERR_USER_DENIED
    end
```

### 6.3 A2A delegation (Phase 2)

```mermaid
sequenceDiagram
    autonumber
    participant AG as Agent
    participant B as A2A Bridge
    participant P as Peer agent
    AG->>B: delegate(task, params)
    B->>P: GET /.well-known/agent-card.json
    P-->>B: Agent Card
    B->>B: validate schema and signature, check attestation
    alt verified
        B->>B: build minimal context (params + allow-listed summary)
        B->>P: send task with attestation token
        P-->>B: task result
        B->>B: treat result as untrusted, scan, tag
    else unverified
        B->>B: restrict to read-only sandbox (SEC-RULE-06), log ERR_A2A_UNVERIFIED
    end
    B-->>AG: result
```

## 7. Data architecture

| Store | Technology | Contents | Lifecycle |
| --- | --- | --- | --- |
| OS keyring | Keychain / Credential Manager / Secret Service | Access/refresh tokens, API keys, DB master key (when available) | Until revoked/deleted |
| Local DB | SQLCipher (key via Argon2id or keyring-held key) | Server list, tool registry + schema hashes, policies, audit log, agent cards, preferences | Until user deletes |
| Fallback secret store | SQLCipher + per-record AES-256-GCM | Secrets when no keyring exists | Until user deletes |
| Ephemeral memory | LangGraph state, RAM | Messages, reasoning traces, pending calls | Cleared at session end |
| Backend DB | PostgreSQL | Device registry, synced settings, uploaded audit (opt-in) | Retention policy |

## 8. Deployment architecture

### 8.1 Primary (free): `docker compose`

```mermaid
flowchart LR
    DEV["Desktop app (Enterprise profile)"] -- "HTTPS (local TLS or tunnel)" --> API["backend (FastAPI)"]
    API --> PG[("PostgreSQL")]
    API --> KC["Keycloak"]
```

- Services: `backend`, `postgres`, `keycloak`. No Redis in the MVP (rate limiting in-process / PostgreSQL).
- Multi-stage Docker build, `python:3.11-slim`, non-root user, read-only root filesystem, explicit CPU/memory limits, health checks.

### 8.2 Optional: AWS (Terraform, short-lived)

```mermaid
flowchart LR
    ALB["ALB (HTTPS)"] --> ECS["ECS Fargate: FastAPI"]
    ECS --> RDS[("RDS PostgreSQL (small)")]
    ECS --> CW["CloudWatch Logs"]
```

- One Terraform configuration: ECS Fargate service, small RDS PostgreSQL, ALB, least-privilege IAM, CloudWatch logs, **AWS Budget alarm**.
- Run only for a deployment test and the demo, then `terraform destroy`.
- Keep each AWS account **standalone** (do not join an AWS Organization or Control Tower — free-tier credits would expire immediately). No NAT gateway.
- The full V1 topology (Aurora Serverless v2, ElastiCache, WAF) is retained only as a documented *production target*, not built.

## 9. Phase 2 — multi-agent components

| Component | Responsibility |
| --- | --- |
| Agent Card Resolver | Fetch/validate `/.well-known/agent-card.json` (A2A v1.0 schema), check ownership/capabilities |
| Workload Attestation Manager | Issue/verify short-lived attestation tokens; verify runtime identity |
| Context Isolation Bridge | Build minimal-context payloads (parameters + allow-listed summary); never raw history or user identity |
| Delegation Graph (UI) | Visualise agents, trust state, task flow |

## 10. Spec baseline (pinned in Week 1)

| Spec | Baseline | Notes to verify at pin time |
| --- | --- | --- |
| MCP | **2026-07-28** (latest stable at time of writing) | Stateless core (no `initialize`, no `Mcp-Session-Id`); `server/discover`; per-request `_meta`; `Mcp-Method`/`Mcp-Name` headers; `-32022` on version mismatch; HTTP+SSE deprecated; DCR deprecated in favour of CIMD; RFC 9207 `iss` validation by clients |
| MCP fallbacks | 2025-11-25, 2025-06-18 | Negotiated per server; behaviour differences documented in contract tests |
| A2A | **v1.0** | Agent Card at `/.well-known/agent-card.json`; bindings JSON-RPC / gRPC / HTTP+JSON — JSON-RPC first |
| OAuth | OAuth 2.1 draft + RFC 7636, 8414, 8707, 9207, 9728 | Re-check draft status at pin time |
| OIDC | Core 1.0 | Backend sign-in only |

> **Rule:** the Week-1 task *"Pin and snapshot specs"* stores the exact spec text/commit used in `docs/specs/` so tests and reviews reference a fixed version.

## 11. Cross-cutting concerns

| Concern | Approach |
| --- | --- |
| Logging | Structured JSON; redaction filter; no secrets; audit log is hash-chained |
| Errors | Stable error codes (SRS §7); no silent exception suppression |
| Async | All network/IPC operations `async/await`; no blocking I/O on the event loop |
| Config | Typed settings (Pydantic); secrets only via Vault |
| Observability | Protocol inspector (local); optional audit upload (Enterprise, opt-in) |
| Supply chain | Lockfiles, SBOM, dependency audit in CI, minimal dependencies (new dependency ⇒ ADR note) |
