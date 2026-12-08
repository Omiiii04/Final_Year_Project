# Architecture Decision Log (ADR) — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Format:** Context → Decision → Consequences. Status: **Accepted** unless stated. New decisions append here; changing a decision adds a new ADR that supersedes the old one. A new third-party dependency needs a short entry (purpose, licence, maintenance, alternatives).

| ID | Title | Status |
| --- | --- | --- |
| ADR-001 | Electron desktop first; web/mobile as remote-only thin clients | Accepted |
| ADR-002 | Python sidecar "Core" behind a local authenticated IPC | Accepted |
| ADR-003 | MCP 2026-07-28 baseline with version negotiation | Accepted |
| ADR-004 | A2A v1.0 baseline, JSON-RPC binding first | Accepted |
| ADR-005 | Two independent identity axes (Profile vs server authorization) | Accepted |
| ADR-006 | OAuth client identification order: CIMD → pre-registered → DCR | Accepted |
| ADR-007 | Vault crypto design (corrects V1) | Accepted |
| ADR-008 | Policy Engine in code; prompt rules are a second layer | Accepted |
| ADR-009 | Container-first backend; compose primary, AWS optional via Terraform | Accepted |
| ADR-010 | Monorepo layout | Accepted |
| ADR-011 | Single `AGENTS.md` for coding agents | Accepted |
| ADR-012 | Backend: FastAPI + PostgreSQL + Keycloak; Redis dropped from MVP | Accepted |
| ADR-013 | Measurable performance targets | Accepted |
| ADR-014 | Sync scope: settings/registry only; Guest makes no backend calls | Accepted |
| ADR-015 | Minimal-context A2A delegation (resolves a V1 contradiction) | Accepted |
| ADR-016 | Sidecar packaging approach | **Proposed** — decide after Week-1 spike |

---

### ADR-001 — Electron desktop first; web/mobile as remote-only thin clients
**Context:** V1 required parity across desktop, web and mobile. Browsers and phones cannot spawn local STDIO processes or use the desktop keychain the same way, so full parity contradicts the STDIO requirement.
**Decision:** Build the **Electron** desktop app first (Windows/macOS/Linux). Web (PWA) and mobile come later as **remote-only** clients (remote MCP servers + backend), with no STDIO.
**Consequences:** Parity target becomes desktop-only (NFR-302). Tauri/Flutter dropped from the stack. Electron needs explicit hardening (NFR-203). Phase 3 documents the thin clients; a paired relay to desktop tools is out of scope until it has its own threat model.

### ADR-002 — Python sidecar "Core" behind a local authenticated IPC
**Context:** The team's strengths (LangGraph, FastAPI, MCP/A2A Python SDKs) are in Python; Electron is Node/TypeScript. Secrets must not live in the UI process.
**Decision:** The Shell (Electron + React) is UI-only. A **Python sidecar** owns the Vault, OAuth, MCP sessions, Policy Engine and agent. Communication: JSON-RPC 2.0 over a **Unix domain socket / Windows named pipe** with owner-only permissions and a per-launch random token. No TCP listener.
**Consequences:** Strong process isolation; the same Core API can later serve other clients. Cost: packaging a Python runtime with the app (ADR-016) and a supervisor for crash recovery. Rejected: all-Node implementation (loses Python SDK/LangGraph); localhost HTTP (exposes a port to other local processes).

### ADR-003 — MCP 2026-07-28 baseline with version negotiation
**Context:** The latest stable MCP revision (2026-07-28) has a stateless core (no `initialize`, no `Mcp-Session-Id`), `server/discover`, required routing headers, deprecated HTTP+SSE and deprecated DCR in favour of CIMD, and requires clients to validate a present `iss`. V1 assumed the 2025 shape.
**Decision:** Target 2026-07-28; negotiate down to 2025-11-25 / 2025-06-18 per server; legacy HTTP+SSE only via a per-server opt-in.
**Consequences:** V1's `active_sessions` becomes `server_authorizations`; "handshake" timing is redefined (ADR-013). Specs are pinned and snapshotted in Week 1; contract tests cover each negotiated revision.

### ADR-004 — A2A v1.0 baseline, JSON-RPC binding first
**Context:** A2A is a Linux Foundation project; v1.0 serves Agent Cards at `/.well-known/agent-card.json` (V1 used `agent.json`, renamed in v0.3).
**Decision:** Implement v1.0 with the JSON-RPC binding first; gRPC/HTTP+JSON bindings are optional extras.
**Consequences:** Uses the official A2A SDK where it fits; Agent Card schema validation is mandatory.

### ADR-005 — Two independent identity axes
**Context:** V1 treated "Guest/Enterprise" and "authenticated to an MCP server" as one concept.
**Decision:** **Profile** (Guest/Enterprise = relationship with our backend) is independent of **server authorization** (tokens for a particular MCP server).
**Consequences:** Guest can authorise remote servers; Enterprise can use unauthenticated local servers; UI shows both states separately.

### ADR-006 — OAuth client identification order
**Context:** DCR is deprecated in the newest MCP revision in favour of Client ID Metadata Documents; many servers still use DCR or pre-registration.
**Decision:** Prefer **CIMD**, then **pre-registered** clients, then **DCR** (flagged "legacy").
**Consequences:** Needs a published client metadata document URL for the app; tests cover all three paths.

### ADR-007 — Vault crypto design (corrects V1)
**Context:** V1 specified "SQLCipher + AES-256-GCM + Argon2id", which implies SQLCipher uses GCM. SQLCipher 4 encrypts pages with AES-256-CBC and authenticates them with HMAC; it does not use GCM. Also V1 listed C++ for the vault.
**Decision:** Preferred store = OS keyring via Python `keyring`. Fallback: passphrase → **Argon2id** → master key → opens the **SQLCipher** database; each secret value is additionally sealed with **AES-256-GCM** (random 96-bit nonce, AAD = `kind|owner|alias`).
**Consequences:** Defence in depth and tamper-binding of rows. No C++ component is needed. Argon2id cost parameters are tuned on the reference machine and stored in the DB header.

### ADR-008 — Policy Engine in code; prompt rules are a second layer
**Context:** V1's memory spec enforced safety through system-prompt wording ("never invent functions…"), which prompt injection can defeat.
**Decision:** A deterministic Policy Engine gates every tool call (registry status, schema, redaction, policy, approval, audit). The agent has no reference to transports.
**Consequences:** Guarantees are testable (TC-POL-*). The prompt still states the rules but is not relied on.

### ADR-009 — Container-first backend; compose primary, AWS optional via Terraform
**Context:** The team wants free options. The AWS Free Tier now gives time-limited credits (new accounts only), and ECS/RDS/ALB consume them quickly.
**Decision:** Primary target is `docker compose` (backend + PostgreSQL + Keycloak). AWS (ECS Fargate + small RDS + ALB) is described by one Terraform configuration, run only for a short test/demo and then destroyed. Accounts stay standalone (no AWS Organization/Control Tower) and have a Budget alarm. V1's Aurora Serverless v2 / ElastiCache / WAF remain a documented production target only.
**Consequences:** Zero-cost demo path; AWS skills still demonstrated.

### ADR-010 — Monorepo layout
**Decision:** `apps/desktop`, `services/core`, `services/backend`, `packages/protocol`, `tests/fixtures/security-lab`, `infra/`, `docs/specs`, `Documentations/`.
**Consequences:** One PR can change protocol + both sides; CODEOWNERS maps folders to roles; agents get a clear map.

### ADR-011 — Single `AGENTS.md` for coding agents
**Context:** The team will use Claude Code and Codex; both read `AGENTS.md` (Claude Code via a one-line `CLAUDE.md` pointer).
**Decision:** One root `AGENTS.md` is the source of truth; pointer files only for agents actually used.
**Consequences:** No divergence between agent instruction files. Agents may open PRs, never merge; protected paths need owner review.

### ADR-012 — Backend: FastAPI + PostgreSQL + Keycloak; Redis dropped from MVP
**Decision:** FastAPI + Pydantic v2 + PostgreSQL; Keycloak as the reference OIDC provider (container); rate limiting in-process/PostgreSQL. Redis/ElastiCache deferred.
**Consequences:** Fewer moving parts and lower cost; may revisit for scale.

### ADR-013 — Measurable performance targets
**Context:** V1 targets ("handshake < 150 ms", "remote < 350 ms") were undefined, and the 2026-07-28 spec has no `initialize` handshake.
**Decision:** p95 over ≥ 200 runs on a recorded reference machine; local = spawn → first successful `tools/list` against the project's reference stub (client overhead only); remote = first `tools/list` with cached token/discovery, excluding first-time interactive login; recovery = disconnect → first successful request ≤ 2 s.
**Consequences:** Targets are testable; third-party server start-up is excluded and reported separately.

### ADR-014 — Sync scope and Guest isolation
**Decision:** Guest makes **zero** backend calls. Enterprise sync carries settings and registry metadata only; tokens/keys/Vault content are never synced. Audit upload is opt-in, TLS 1.3, hash-chained.
**Consequences:** Clean privacy claim; verified by network-capture test (TC-BE-01).

### ADR-015 — Minimal-context A2A delegation
**Context:** V1 said both "preserve parent conversation context" (blueprint) and "exclude parent history" (memory spec).
**Decision:** Send only explicit task parameters plus an allow-listed summary; never raw history, user identity or unrelated tool definitions.
**Consequences:** Delegation may need richer parameters from the agent; tested by payload assertions (TC-A2A-03).

### ADR-016 — Sidecar packaging approach *(Proposed)*
**Context:** The Python Core must ship inside the Electron installers for three OSes.
**Options:** (a) PyInstaller/Nuitka-built single binary; (b) embedded Python runtime + wheels; (c) `uv`-managed environment on first run.
**Decision:** To be made after the Week-1 spike. Criteria: install size, start-up time vs NFR-101, code-signing friendliness, update story, reproducibility.
