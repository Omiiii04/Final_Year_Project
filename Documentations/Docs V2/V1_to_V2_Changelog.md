# V1 → V2 Changelog

Docs V1 is kept untouched in `Documentations/Docs V1/` as project history. This file lists what changed, why, and what the team still needs to decide or verify.

## 1. Document map

| V1 document | V2 document | Nature of change |
| --- | --- | --- |
| `PRD.md` | [PRD.md](PRD.md) | Rewritten: desktop-first scope, phases, Sam persona, accurate evidence wording |
| `SRS.md` | [SRS.md](SRS.md) | Rewritten: requirement IDs kept, new sections (policy, backend, UI), measurable NFRs, error catalogue |
| `SDD.md` | [SDD.md](SDD.md) | Rewritten: sidecar design, Core API, corrected vault crypto, new schemas, Policy Engine |
| `Architectural_Blueprint.md` | [Architecture.md](Architecture.md) | Rewritten: Mermaid diagrams, trust boundaries, spec baseline, free-first deployment |
| `UI_UX_Design_Specification_Frontend_System_Architecture.md` | [UI_UX_Specification.md](UI_UX_Specification.md) | Extended: states, approval dialog spec, **corrected colour tokens**, WCAG 2.2 AA |
| `AI_Central_Memory_…_Specification.md` | [Runtime_Agent_Governance.md](Runtime_Agent_Governance.md) | Re-founded: rules enforced in code (Policy Engine) |
| `Operational_Security_Rules.md` | [Security_Gate.md](Security_Gate.md) | Extended: 4 new rules, per-feature gate, CI jobs, waivers |
| `Implementation_Roadmap.md` | [Implementation_Plan.md](Implementation_Plan.md) | 32 weeks → **6 weeks**, task cards, demo script, cut list |
| `Team_Roles.md` | [Team_Roles.md](Team_Roles.md) | Roles kept; stack updated; V2-new modules given proposed owners |
| — | [Threat_Model.md](Threat_Model.md) | **New** (44 threats, residual risks) |
| — | [Test_Cases.md](Test_Cases.md) | **New** (94 test cases, Security Lab fixtures, traceability) |
| — | [Architecture_Decision_Log.md](Architecture_Decision_Log.md) | **New** (16 ADRs) |
| — | `/AGENTS.md`, `/CLAUDE.md`, `.github/…` | **New**: coding-agent governance and PR/CI scaffolding |

## 2. Decisions that changed direction

| # | V1 | V2 | Why |
| --- | --- | --- | --- |
| 1 | Desktop + web + mobile at once; "feature parity everywhere" | Electron first; web/mobile remote-only later | Browsers/phones cannot run local STDIO or use the same keychain |
| 2 | UI framework undecided (Electron/Tauri/Flutter) | Electron + React/TS; Python sidecar Core | One decision; keeps Python strengths |
| 3 | HTTP+SSE, `initialize` handshake, `active_sessions` | Streamable HTTP, `server/discover`, `server_authorizations` | Current MCP spec (2026-07-28) is stateless; SSE deprecated |
| 4 | DCR assumed | CIMD → pre-registered → DCR | DCR deprecated in the newest MCP revision |
| 5 | PKCE + RFC 8707 only | + RFC 9207 `iss` validation, SSRF guard, no token passthrough | Mix-up, SSRF and confused-deputy attacks |
| 6 | `agent.json` | `/.well-known/agent-card.json`, A2A v1.0 | Renamed in the A2A spec |
| 7 | Safety via prompt rules | Policy Engine in code | Prompt rules can be injected away |
| 8 | AWS Fargate + Aurora + ElastiCache + WAF | `docker compose` primary; optional Terraform for Fargate + small RDS | Free-tier-first; credits are limited |
| 9 | 32-week plan | 6-week agent-assisted plan | Team decision |
| 10 | Guest "zero telemetry" but backend stores audit logs | Guest makes **no** backend calls; sync = settings only | Resolves contradiction |

## 3. Corrections of V1 inconsistencies

| Issue in V1 | Resolution |
| --- | --- |
| "SQLCipher + AES-256-GCM" implied SQLCipher uses GCM (it uses AES-256-CBC + HMAC) | ADR-007: Argon2id-keyed SQLCipher **plus** per-record AES-256-GCM; no C++ needed |
| Blueprint: delegation "preserves parent context"; Memory spec: "exclude parent history" | ADR-015: minimal-context delegation |
| Colour tokens claimed ≥ 4.5:1 contrast but Success/Warning on white (2.54, 1.51) and Brand/Danger on dark (3.38) failed | UI spec §7.1 adds text-safe variants |
| "Remote connection < 350 ms" included an undefined handshake and (implicitly) login | NFR-102 redefined with measurement method |
| "Local handshake < 150 ms" would include third-party server start-up | NFR-101 measures client overhead against a reference stub |
| `ERR_SSE_DISCONNECT` (transport-specific) | `ERR_TRANSPORT_DISCONNECT` |
| Guest/Enterprise conflated with "authenticated to a server" | ADR-005 two identity axes |
| Certificate pinning for all remote MCP servers (impractical) | TLS verification for all; pinning optional for Enterprise-registered servers |
| 4 members, 3 roles | Kept as in V1, flagged as an open item in Team_Roles |
| Evidence wording "100 % of … implementations contained critical flaws" | Reworded to "every tested server had at least one critical flaw" pending source re-check |
| SEC-RULE-05 severity Medium for local code execution | Raised to High |

## 4. Open items for the team

1. **Name-to-role mapping** (3 roles / 4 members) — Team_Roles §1.
2. **ADR-016 sidecar packaging** — decide after the Week-1 spike.
3. **Re-verify protocol facts** against the pinned spec text in Week 1 (Architecture §10); the documents were written from the specs' published change summaries, so details such as header names, error codes and Agent Card fields must be checked against the actual text.
4. **Re-verify the cited papers** (PRD §2) before final submission.
5. **Reference machine** — record in Week 1 (Test_Cases §8).
6. **GitHub settings** — enable branch protection, secret scanning, Dependabot; add real GitHub handles to CODEOWNERS.
7. **Publish a Client ID Metadata Document URL** for the app (ADR-006) — needs a stable HTTPS location (e.g. GitHub Pages).
8. **AWS** — keep the two new accounts standalone; set Budget alarms before any deployment.

## 5. What was deliberately not changed

Project title and team; two-phase structure (MCP then A2A); module names (AuthManager, SecureKeyringVault, MCPSessionEngine, AgentExecutionEngine, A2ABridge); the four-tier model; KPI intent; SEC-RULE-01…06 numbering; the context-window allocation percentages; RACI role definitions.
