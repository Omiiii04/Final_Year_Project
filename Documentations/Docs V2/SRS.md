# Software Requirements Specification (SRS) — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible Agent-to-Agent (A2A) Interoperability
**Document version:** 2.0 (supersedes `Docs V1/SRS.md`)
**Status:** Draft for team + guide review
**Related:** [PRD](PRD.md) · [SDD](SDD.md) · [Architecture](Architecture.md) · [Threat Model](Threat_Model.md) · [Test Cases](Test_Cases.md) · [Changelog](V1_to_V2_Changelog.md)

---

## 1. Introduction

### 1.1 Purpose

This SRS defines the functional, non-functional, interface, security and constraint requirements for a **desktop-first MCP client** that centralises authentication, credential storage, MCP transport management, tool-call governance and (in Phase 2) A2A delegation, so that host AI applications no longer each re-implement them.

### 1.2 Scope of this revision

| Item | V1 | V2 |
| --- | --- | --- |
| Delivery order | Desktop + web + mobile in parallel | **Electron desktop first**; web and mobile are *remote-only thin clients* in Phase 3 (documented, not built in the 6-week plan) |
| MCP baseline | 2025-era (HTTP+SSE, `initialize`) | **MCP 2026-07-28** (stateless Streamable HTTP, `server/discover`); older revisions via negotiation; HTTP+SSE only as an opt-in legacy fallback |
| A2A baseline | `/.well-known/agent.json` | **A2A v1.0**, `/.well-known/agent-card.json` |
| Safety rules | Enforced by system-prompt wording | Enforced in **code** by a Policy Engine; prompt is a second layer |
| Timeline | 32 weeks | **6 weeks** (4 core MVP + 2 extension/hardening), agent-assisted development |

### 1.3 Conventions

- **MUST / SHALL** mandatory · **SHOULD** recommended · **MAY** optional.
- `FR-xxx` functional · `NFR-xxx` non-functional · `INT-xxx` interface · `CON-xxx` constraint · `SEC-RULE-xx` security rule (see [Security Gate](Security_Gate.md)).
- IDs kept from V1 retain their number. New or materially changed V2 requirements are tagged **[V2-NEW]** or **[V2-CHANGED]**.
- Every requirement has a priority: **P0** = MVP (Weeks 1–4), **P1** = Phase 2 (Weeks 5–6), **P2** = Phase 3 / future.
- Every requirement is traced to at least one test case in [Test_Cases.md](Test_Cases.md) and (where security-relevant) one threat in [Threat_Model.md](Threat_Model.md).

### 1.4 Glossary

| Term | Meaning |
| --- | --- |
| **MCP** | Model Context Protocol — connects LLM applications to tools/data. |
| **A2A** | Agent2Agent protocol (Linux Foundation) — agent discovery and delegation. |
| **PRM** | Protected Resource Metadata (RFC 9728). |
| **AS** | Authorization Server. |
| **CIMD** | Client ID Metadata Document — a URL-based OAuth client identifier. |
| **Core** | The Python sidecar process that owns secrets, auth, MCP sessions, the agent and the Policy Engine. |
| **Shell** | The Electron main + renderer processes (UI only; holds no secrets). |
| **Profile** | Guest or Enterprise — *who the user is to our backend*. Independent of per-server authorization. |
| **Server authorization** | OAuth tokens a user holds for one specific MCP server. |
| **Policy Engine** | Deterministic code that decides whether a tool call may run. |

---

## 2. Overall Description

### 2.1 Product perspective

```mermaid
flowchart LR
    U["User"] --> SH["Shell (Electron UI)"]
    SH -- "Core API (local IPC)" --> CORE["Core (Python sidecar)"]
    CORE --> VAULT["Vault: OS keyring / SQLCipher"]
    CORE --> LOCAL["Local MCP servers (STDIO)"]
    CORE --> REMOTE["Remote MCP servers (Streamable HTTP)"]
    CORE --> AS["Authorization servers"]
    CORE -. "Enterprise profile only" .-> BE["Backend (FastAPI)"]
    CORE -. "Phase 2" .-> A2A["A2A peer agents"]
```

### 2.2 User classes

| Class | Description |
| --- | --- |
| Guest user | Local-only profile. No account, no backend contact. Uses STDIO tools and any remote server they configure themselves. |
| Enterprise user | Signs in to the backend (OIDC). Gets settings/registry sync and optional audit upload. |
| Autonomous agent | The built-in LangGraph agent (and, in Phase 2, peer agents) acting through the Policy Engine. Never a trusted principal. |
| Developer / contributor | Humans and coding agents building the project (governed by `AGENTS.md`). |

### 2.3 Two independent identity axes **[V2-CHANGED]**

V1 mixed "Guest/Enterprise" with "authenticated to an MCP server". V2 separates them:

| Axis | Values | Controls | Mechanism |
| --- | --- | --- | --- |
| **Profile** | Guest · Enterprise | Whether the backend is contacted (sync, registry, audit upload) | OIDC sign-in to the backend IdP (Keycloak in the reference deployment) |
| **Server authorization** | none · API key · OAuth 2.1 + PKCE | Whether a given MCP server accepts our calls | Per-server flow, tokens stored in the Vault |

A Guest can authorise against a remote MCP server. An Enterprise user can use an unauthenticated local server.

### 2.4 Operating environment

- **Phase 1–2 (built):** Windows 10/11, macOS 12+, Linux (desktop, via Electron).
- **Phase 3 (documented only):** web (PWA) and mobile, remote-only (see §8).
- Core: Python 3.11+. Shell: Node.js LTS + Electron, React + TypeScript.
- Backend: Python FastAPI + PostgreSQL in Docker; Keycloak for OIDC in the reference deployment.

### 2.5 Constraints

| ID | Constraint |
| --- | --- |
| CON-01 | Free-tier-first: the system MUST be fully demonstrable with `docker compose` on a laptop at zero cost. AWS (ECS Fargate + RDS) is an optional deployment target. |
| CON-02 | Custom identity providers, legacy OAuth grants (implicit, password) and raw binary execution outside the sandbox are out of scope. |
| CON-03 | Four-person team, 6-week plan, agent-assisted development governed by `AGENTS.md`. |
| CON-04 | Open-source licence: Apache-2.0; third-party licences MUST be compatible. |

### 2.5.1 Assumptions and dependencies

- The MCP and A2A specifications may revise during the project; the **Spec Baseline** (Architecture §10) pins exact versions in Week 1 and every protocol requirement is verified against the pinned text.
- Official SDKs (`mcp`, `a2a-sdk`) are used where they satisfy the requirement; otherwise a thin, tested adapter is written.

---

## 3. External Interface Requirements

| ID | Interface | Standard | Security requirement |
| --- | --- | --- | --- |
| INT-01 | Local MCP server pipe | MCP STDIO | Fully qualified executable path, scrubbed environment, no shell (SEC-RULE-05) |
| INT-02 | Remote MCP | Streamable HTTP; legacy HTTP+SSE opt-in | TLS ≥ 1.2 using the system trust store (TLS 1.3 preferred); optional certificate pinning for Enterprise-registered servers **[V2-CHANGED]** |
| INT-03 | Protected-resource discovery | RFC 9728 (`WWW-Authenticate: resource_metadata`, well-known fallback) | HTTPS only; SSRF guard on every discovered URL |
| INT-04 | Authorization provider | OAuth 2.1, RFC 7636 PKCE, RFC 8414 / OIDC discovery, RFC 8707 resource indicators, RFC 9207 `iss` | Reject non-PKCE (S256), reject `iss` mismatch, bind audience |
| INT-05 | Credential storage | macOS Keychain, Windows Credential Manager/DPAPI, Linux Secret Service | OS access control; encrypted SQLCipher fallback |
| INT-06 | Inter-agent | A2A v1.0 (JSON-RPC binding first) | Agent Card validation, workload attestation, read-only sandbox for unverified agents |
| INT-07 | **Core API** (Shell ↔ Core) **[V2-NEW]** | JSON-RPC 2.0 over Unix domain socket / Windows named pipe | Per-launch random token, peer-credential check, no TCP listener, no secrets in responses |
| INT-08 | Backend API (Enterprise only) **[V2-NEW]** | HTTPS REST + OpenAPI (FastAPI) | TLS 1.3, OIDC bearer tokens (aud/iss/exp validated), Pydantic validation |

---

## 4. Functional Requirements

### 4.1 Identity & authorization (FR-100)

| ID | Requirement | Pri | Status vs V1 |
| --- | --- | --- | --- |
| FR-101 | The app SHALL support **Guest** and **Enterprise** profiles and let the user switch between them (§2.3). | P0 | changed |
| FR-102 | OAuth for remote MCP servers SHALL use the Authorization Code flow with **PKCE (S256)** via the system browser. Embedded webviews SHALL NOT be used. | P0 | kept |
| FR-103 | On HTTP 401 the client SHALL discover the PRM from the `resource_metadata` parameter of `WWW-Authenticate`, falling back to the RFC 9728 well-known URI. | P0 | kept |
| FR-104 | The client SHALL reject any authorization server whose metadata does not advertise `S256` in `code_challenge_methods_supported`, returning `SEC_ERR_PKCE_UNSUPPORTED`. | P0 | kept |
| FR-105 | The client SHALL discover AS metadata via RFC 8414 (with OIDC discovery as fallback) and validate that the issuer in the metadata equals the issuer used to fetch it. | P0 | new |
| FR-106 | Authorization and token requests SHALL include the RFC 8707 `resource` parameter naming the target MCP server; the client SHALL verify the audience of the resulting token matches that server and SHALL reject cross-server reuse. | P0 | new |
| FR-107 | If the authorization response carries `iss` (RFC 9207) the client SHALL compare it to the recorded issuer **before** redeeming the code and abort on mismatch (`SEC_ERR_ISS_MISMATCH`). | P0 | new |
| FR-108 | Client identification SHALL be attempted in this order: **Client ID Metadata Document (CIMD)** → pre-registered client → Dynamic Client Registration (legacy, flagged deprecated in UI/logs). | P0 | new |
| FR-109 | The redirect handler SHALL use a loopback listener on an ephemeral port bound to `127.0.0.1` (or a registered app link), generate a fresh `state` per attempt, and accept exactly one callback. | P0 | new |
| FR-110 | On `403 insufficient_scope` the client SHALL perform step-up authorization requesting only the additional scope needed (scope minimisation). | P1 | new |
| FR-111 | The client SHALL NOT forward a token issued for server A to server B or to any upstream API (no token passthrough). | P0 | new |
| FR-112 | Enterprise sign-in SHALL use OIDC Authorization Code + PKCE against the backend IdP; the resulting tokens are stored like any other secret. | P0 | new |

### 4.2 Credential & vault security (FR-200)

| ID | Requirement | Pri | Status |
| --- | --- | --- | --- |
| FR-201 | Secrets SHALL be stored in the native OS keyring (Keychain / Credential Manager / Secret Service). | P0 | kept |
| FR-202 | If no keyring is available the Vault SHALL fall back to an encrypted store: a **SQLCipher** database opened with a key derived by **Argon2id**; individual secret values SHALL additionally be sealed with **AES-256-GCM** (unique nonce per record, associated data = record type + server id). | P0 | changed (V1 implied SQLCipher uses GCM; it does not — see ADR-007) |
| FR-203 | Tokens SHALL be refreshed automatically before expiry (default: when ≤ 20 % of lifetime or ≤ 60 s remain). | P0 | kept |
| FR-204 | The Shell (renderer and main) SHALL never receive raw secrets; it receives opaque **aliases** only. | P0 | new |
| FR-205 | The Vault SHALL support lock/unlock and auto-lock on inactivity (default 15 min) for the fallback store. | P1 | new |
| FR-206 | Secrets in memory SHALL be held in the smallest scope possible and overwritten on release where the runtime allows (best-effort zeroization; documented limits for Python). | P1 | new |
| FR-207 | Forgotten fallback-vault passphrase SHALL NOT be recoverable; recovery = wipe + re-authorise. The UI SHALL state this before first use. | P0 | new |

### 4.3 MCP transport & tool safety (FR-300)

| ID | Requirement | Pri | Status |
| --- | --- | --- | --- |
| FR-301 | STDIO servers SHALL run as isolated child processes: absolute executable path, no shell, scrubbed/allow-listed environment, working directory confined, resource limits where the OS supports them. | P0 | kept |
| FR-302 | Remote servers SHALL be reached via **Streamable HTTP**. Legacy HTTP+SSE SHALL be available only behind an explicit per-server "legacy transport" opt-in and flagged in the UI. | P0 | changed |
| FR-303 | Every tool definition SHALL be validated (JSON Schema + SEC-RULE-04 heuristics) before it is exposed to the agent or the UI. | P0 | kept |
| FR-304 | The client SHALL negotiate the protocol version, use `server/discover` where the server supports the 2026-07-28 revision, send required routing headers (`Mcp-Method`, `Mcp-Name`) and per-request metadata, and fall back to older revisions only when the server cannot speak the newest. | P0 | new |
| FR-305 | Dropped connections SHALL recover with exponential backoff and jitter; first successful request after a transient disconnect SHALL complete within 2 s (NFR-301). | P0 | kept |
| FR-306 | A **schema hash** (SHA-256 of the canonicalised tool definition) SHALL be stored per tool. A changed hash SHALL mark the tool `SUSPECT_SCHEMA` and require re-approval (anti "rug-pull"). | P0 | new |
| FR-307 | A tool whose name collides with an already-registered tool from another server SHALL be namespaced and flagged (anti tool-shadowing). | P0 | new |
| FR-308 | STDIO crash recovery: restart up to 3 times with exponential backoff, then mark the server `DEGRADED`. | P0 | kept |
| FR-309 | Discovered URLs (PRM, AS metadata, redirect URIs) SHALL pass an SSRF guard: HTTPS only, no private/loopback/link-local targets unless the user explicitly allow-lists the host, bounded redirects and response size. | P0 | new |
| FR-310 | Tool outputs SHALL be treated as **untrusted data**: size-limited, scanned for prompt-injection indicators, and tagged before reaching the LLM context. | P0 | new |

### 4.4 Agent execution & Policy Engine (FR-500) **[V2-NEW section]**

| ID | Requirement | Pri |
| --- | --- | --- |
| FR-501 | The agent SHALL be able to invoke only tools present in the validated Tool Registry with status `VALID`. | P0 |
| FR-502 | Each tool SHALL have an execution policy: `ALWAYS_ALLOW`, `REQUIRE_CONFIRMATION`, or `DENY`. Unknown tools and tools annotated destructive/open-world default to `REQUIRE_CONFIRMATION`. Server-supplied annotations are **hints only** and never lower a policy. | P0 |
| FR-503 | A confirmation SHALL display the server, tool, **exact arguments**, and the reason; approval SHALL be bound to that exact call (no reuse). Denial returns `ERR_USER_DENIED` and is remembered for the task. | P0 |
| FR-504 | Arguments and prompts SHALL be scanned for secrets and redacted before reaching the LLM or logs. | P0 |
| FR-505 | The context window SHALL follow the budget in the Runtime Governance spec (20 / 30 / 35 / 15 %). | P1 |
| FR-506 | Every Policy Engine decision (allow, prompt, deny, approve, deny-by-user) SHALL be written to the tamper-evident audit log. | P0 |
| FR-507 | The agent SHALL be bounded: maximum steps, maximum tool calls, per-call timeout, and loop detection. | P0 |
| FR-508 | The Policy Engine SHALL be a code path the agent cannot bypass: all tool calls go through it; there is no direct agent → transport call. | P0 |

### 4.5 Agent-to-Agent interoperability (FR-400)

| ID | Requirement | Pri | Status |
| --- | --- | --- | --- |
| FR-401 | The client SHALL fetch and validate Agent Cards from `/.well-known/agent-card.json` against the pinned A2A v1.0 schema. Malformed cards are rejected. | P1 | changed |
| FR-402 | Delegation SHALL use **minimal-context isolation**: only explicit task parameters and an allow-listed summary are sent; parent conversation history, user identity and unrelated tool definitions are excluded. | P1 | changed (V1 said "context-preserving" while the memory spec said "exclude history" — resolved) |
| FR-403 | The client SHALL issue and verify short-lived cryptographic workload attestation tokens for delegation. | P1 | kept |
| FR-404 | If the card carries a signature it SHALL be verified; cards without a valid signature or attestation run in **read-only sandbox mode** (SEC-RULE-06). | P1 | new |
| FR-405 | A2A calls SHALL use credentials separate from MCP credentials (no reuse). | P1 | new |
| FR-406 | The UI SHALL show a delegation graph with trust indicators per agent. | P1 | new |

### 4.6 Backend & synchronisation (FR-600) **[V2-NEW section]**

| ID | Requirement | Pri |
| --- | --- | --- |
| FR-601 | **Guest mode makes zero network calls to the backend** (verifiable by test). Audit logs stay local. | P0 |
| FR-602 | Enterprise sync SHALL carry **settings and server-registry metadata only** (names, URIs, policies, schema hashes). Tokens, refresh tokens, keys and Vault contents SHALL NEVER be synced. | P0 |
| FR-603 | Audit upload is **opt-in**, over TLS 1.3, hash-chained so tampering is detectable. | P1 |
| FR-604 | The backend SHALL validate OIDC bearer tokens (signature, `iss`, `aud`, `exp`) on every request and enforce per-user data isolation. | P0 |
| FR-605 | The backend SHALL expose a device registry (register / list / revoke device). | P1 |
| FR-606 | The backend SHALL ship as a container and run from `docker compose` with PostgreSQL and Keycloak; an AWS Terraform profile is optional. | P0 |

### 4.7 User interface (FR-700) **[V2-NEW section]**

| ID | Requirement | Pri |
| --- | --- | --- |
| FR-701 | Three-pane workspace: navigation (260 px), central workspace, protocol inspector (320 px), responsive down to narrow windows. | P0 |
| FR-702 | The protocol inspector SHALL show JSON-RPC frames, PKCE/OAuth steps, audience checks and schema alerts, **with secrets redacted**. | P0 |
| FR-703 | Human Approval Dialog per FR-503, keyboard-operable and screen-reader labelled. | P0 |
| FR-704 | Identity switcher (Guest/Enterprise) and server health badges (Active, Expiring, Offline, Degraded, Suspect). | P0 |
| FR-705 | Keyboard shortcuts: `Ctrl/Cmd+K` command palette, `Ctrl/Cmd+L` focus inspector, `Ctrl/Cmd+Shift+A` toggle profile. | P1 |
| FR-706 | Empty, loading, error and offline states for every screen (see UI/UX spec). | P0 |

---

## 5. Non-Functional Requirements

### 5.1 Performance — measurable definitions **[V2-CHANGED]**

All timings are **p95 over ≥ 200 runs** on the documented *reference machine* (Test_Cases §8) and exclude third-party server start-up time, which the project does not control.

| ID | Requirement | Measurement |
| --- | --- | --- |
| NFR-101 | **Local**: client overhead from spawning a STDIO server to the first successful `tools/list` result ≤ **150 ms**. | Measured against the project's reference stub server so only client cost is measured. |
| NFR-102 | **Remote**: time to first successful `tools/list` over Streamable HTTP ≤ **350 ms** with a cached token and cached discovery metadata, excluding network RTT beyond a stated baseline and excluding first-time interactive login. | Local mock remote server with fixed injected latency. |
| NFR-103 | Policy Engine decision latency ≤ 20 ms for non-interactive decisions. | Microbenchmark. |

### 5.2 Security

| ID | Requirement |
| --- | --- |
| NFR-201 | No plaintext secrets on disk, in logs, in crash dumps, in IPC payloads to the Shell, or in the renderer's memory. Verified by an automated secret-scan of the app data directory after the full test suite. |
| NFR-202 | RFC 8707 audience binding enforced for every token (FR-106). |
| NFR-203 | **Electron hardening**: `contextIsolation: true`, `sandbox: true`, `nodeIntegration: false`, strict Content-Security-Policy, no remote content in privileged windows, navigation and new-window blocking, IPC allow-list with sender validation, fuses configured. |
| NFR-204 | Reproducible builds where practical: lockfiles committed, dependencies pinned, SBOM generated per release. |
| NFR-205 | Security-critical modules (`auth`, `vault`, `policy`, `mcp.validation`) SHALL have ≥ 90 % line and ≥ 80 % branch coverage. |
| NFR-206 | No High/Critical findings open at release (Security Gate). |

### 5.3 Reliability

| ID | Requirement |
| --- | --- |
| NFR-301 | Transient remote disconnects recover within **2 s** (backoff with jitter). |
| NFR-302 | **[V2-CHANGED]** Feature parity across Windows, macOS and Linux desktop builds. Web and mobile are remote-only subsets (Phase 3), not parity targets. |
| NFR-303 | The Core SHALL survive Shell crashes and the Shell SHALL reconnect; a Core crash SHALL be detected and restarted by the Shell. |

### 5.4 Usability & accessibility

| ID | Requirement |
| --- | --- |
| NFR-401 | WCAG **2.2 AA**: text contrast ≥ 4.5:1 (the V1 colour tokens did not meet this — corrected in the UI/UX spec), full keyboard navigation, visible focus. |
| NFR-402 | Guest → first tool call within 3 interactions. |

### 5.5 Maintainability & process

| ID | Requirement |
| --- | --- |
| NFR-501 | TypeScript `strict`; Python type-checked (mypy strict on `core`); linters in CI. |
| NFR-502 | Every feature PR passes the **Security Gate** (blocking on High/Critical findings and on any secret). |
| NFR-503 | Coding agents operate under `AGENTS.md`: they may open PRs but never merge; protected paths need human review. |

---

## 6. Data requirements (summary)

Local (SQLCipher / keyring) and backend (PostgreSQL) schemas are specified in the [SDD](SDD.md). Retention: local data until the user deletes it; backend audit upload retained for a configurable period (default 90 days).

## 7. Error code catalogue

| Code | Meaning | Source |
| --- | --- | --- |
| `SEC_ERR_PKCE_UNSUPPORTED` | AS lacks S256 | AuthManager |
| `SEC_ERR_ISS_MISMATCH` | RFC 9207 `iss` ≠ recorded issuer | AuthManager |
| `SEC_ERR_AUDIENCE_MISMATCH` | Token audience ≠ target server | AuthManager |
| `SEC_ERR_SSRF_BLOCKED` | Discovered URL rejected | AuthManager / MCP |
| `ERR_AUTH_EXPIRED` | Token expired and refresh failed | AuthManager |
| `ERR_SCHEMA_INVALID` | Tool schema failed validation | MCP validation |
| `ERR_SCHEMA_CHANGED` | Hash differs from approved schema | MCP validation |
| `ERR_USER_DENIED` | User denied approval | Policy Engine |
| `ERR_POLICY_DENIED` | Policy = DENY or tool not VALID | Policy Engine |
| `ERR_TRANSPORT_DISCONNECT` | Transport lost (replaces V1 `ERR_SSE_DISCONNECT`, now transport-neutral) | MCP engine |
| `ERR_PROC_UNSAFE` | STDIO command rejected (metacharacters, traversal, relative path) | MCP engine |
| `ERR_VAULT_LOCKED` | Fallback vault locked | Vault |
| `ERR_A2A_UNVERIFIED` | Agent card/attestation invalid → read-only sandbox | A2A bridge |

## 8. Out of scope & future work

- Custom identity providers; legacy OAuth grants; arbitrary binary execution outside the sandbox.
- **Phase 3:** remote-only web (PWA) and mobile thin clients; paired relay to reach desktop-local tools (requires its own threat model); Enterprise-Managed Authorization and OAuth client-credentials extensions; MCP Apps and Tasks extensions.

## 9. Requirements traceability

The full matrix (requirement → design element → test → threat) is in [Test_Cases.md §9](Test_Cases.md) and [Threat_Model.md §6](Threat_Model.md).
