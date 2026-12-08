# Implementation Plan — V2 (6 weeks, agent-assisted)

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/Implementation_Roadmap.md` — 32 weeks → 6 weeks)
**Related:** [SRS](SRS.md) · [Test Cases](Test_Cases.md) · [Security Gate](Security_Gate.md) · [Team Roles](Team_Roles.md) · `/AGENTS.md`

---

## 1. Overview

```text
PHASE 1 — CORE MVP (Weeks 1–4)
  W1  Foundations      monorepo · specs pinned · CI + Security Gate · Electron shell + Core · Vault
  W2  Authorization    OAuth 2.1 + PKCE · PRM · iss · audience · SSRF guard · Security Lab (auth)
  W3  MCP + Policy     STDIO + Streamable HTTP · validation · Policy Engine · approvals · inspector
  W4  Agent + Backend  LangGraph agent · FastAPI + compose · MVP demo · FEATURE FREEZE

PHASE 2 — EXTEND & HARDEN (Weeks 5–6)
  W5  A2A              Agent Cards · delegation · context isolation · attestation · graph UI
  W6  Harden & Ship    security audit + pentest · performance · packaging (3 OS) · final demo

PHASE 3 — FUTURE (documented only)
      Remote-only web (PWA) · mobile · paired relay · enterprise extensions
```

**Why 6 weeks is credible:** coding agents (Claude Code, Codex) write most first drafts; the humans' scarce resources are *design decisions, review, and security judgement*. The plan therefore protects review time and keeps scope tight: P0 features first, P1 only after MVP freeze, and a pre-agreed cut list (§8).

## 2. Working agreement

### 2.1 Daily loop (per feature)

1. **Pick a task card** (§5) owned by your role.
2. **Agent session** in its own git branch/worktree (`feat/<area>-<short-name>`), following `AGENTS.md`: write the failing tests first, then the code.
3. **Local checks:** unit + integration tests, linters, type checks.
4. **Open PR** (agents may open PRs, **never merge**). Fill the **Security Gate checklist**.
5. **CI:** tests + security jobs (blocking on High/Critical and any secret).
6. **Human review** by the owning role (protected paths need that role's approval).
7. **Human merges.** Update threat model rows touched by the PR.

### 2.2 Definition of Done (every feature)

- [ ] Requirement IDs listed in the PR; behaviour matches the SRS.
- [ ] Tests written first and passing (unit + the relevant integration/security tests from Test_Cases).
- [ ] Security Gate checklist complete; CI security jobs green (no open High/Critical, no secrets).
- [ ] Threat model rows reviewed/updated; new attack surface ⇒ new row.
- [ ] No secrets in code, logs, fixtures (canaries only).
- [ ] Docs updated (SDD/Architecture/UI spec if design changed; ADR if a decision or new dependency).
- [ ] Reviewed and merged by a human.

### 2.3 Branch & merge rules

`main` is protected: PR required, ≥ 1 human approval, status checks required, no force-push. Protected paths (`services/core/core/auth/`, `…/vault/`, `…/policy/`, `.github/`, `AGENTS.md`) require review by the owning role via CODEOWNERS.

## 3. Weekly plan

Ownership follows V1 roles (see [Team_Roles.md](Team_Roles.md)): **P1** AI/ML/MLOps lead · **P2** Full-stack client (UI & systems) · **P3** Backend & security.

### Week 1 — Foundations

| Role | Tasks |
| --- | --- |
| **P1** | Pin and snapshot specs into `docs/specs/` (MCP 2026-07-28 + fallbacks, A2A v1.0, RFCs); monorepo scaffold; Core API schemas in `packages/protocol`; `docker compose` skeleton (backend, postgres, keycloak); reference machine record |
| **P2** | Electron shell (hardened `webPreferences`, fuses, CSP); `CoreSupervisor` + token handoff; typed preload API; `OsKeyringVault`; three-pane UI skeleton |
| **P3** | CI pipeline with the Security Gate jobs; CODEOWNERS + branch protection; PKCE/S256 utilities; SSRF guard; error-code module; Security Lab fixture scaffolds (`lab-as-ok`, `ref-stub`) |

**Exit:** Shell launches Core over the authenticated pipe on all three OSes; keyring CRUD tested; CI + Security Gate running; specs pinned. *Tests:* TC-UI-01..05, TC-VAULT-01, TC-AUTH-04, TC-PLT-03, TC-SUP-01..04.

### Week 2 — Authorization

| Role | Tasks |
| --- | --- |
| **P3** | `AuthManager`: PRM discovery (RFC 9728), AS metadata (RFC 8414/OIDC), S256 verification, `iss` validation, RFC 8707 resource + audience enforcement, CIMD → pre-registered → DCR, loopback callback; Security Lab: `lab-as-no-pkce`, `lab-as-mixup`, `lab-as-wrong-aud`, `lab-prm-ssrf` |
| **P2** | Fallback vault (SQLCipher + Argon2id + AES-256-GCM); auth UI (issuer confirmation, status); redaction filter; inspector skeleton showing OAuth steps |
| **P1** | Core API server; `StdioConnection` with SEC-RULE-05; LangGraph skeleton with fake LLM; audit log (hash chain) |

**Exit:** a full PKCE login against `lab-as-ok` stores a token in the keychain; every Lab attack in §3 of Test_Cases is rejected. *Tests:* TC-AUTH-01..15, TC-VAULT-02..07, TC-MCP-01, 02, 12, TC-POL-10 (partial).

### Week 3 — MCP transports, validation, Policy Engine

| Role | Tasks |
| --- | --- |
| **P1** | `StreamableHttpConnection` + version negotiation (`server/discover`, headers); reconnect/backoff; legacy SSE opt-in; agent ↔ Policy Engine wiring (no direct transport access) |
| **P3** | Tool validation pipeline + schema hashing + `SUSPECT_SCHEMA`; Policy Engine (registry status, arg validation, redaction, defaults, bounds); Lab: `lab-server-poisoned/rugpull/shadow/injection-output/slow/huge` |
| **P2** | Approval dialog (exact args, keyboard/screen-reader); tool explorer (hash, status, policy switch); protocol inspector with redaction; server health badges |

**Exit:** poisoned/changed tools blocked; unapproved tool call impossible; approval flow end-to-end. *Tests:* TC-MCP-03..11, 13, 14, TC-POL-01..10, 12, TC-UI-07, 08.

### Week 4 — Agent, backend, MVP freeze

| Role | Tasks |
| --- | --- |
| **P1** | LangGraph agent (plan → propose → gate → execute → observe) with bounds; backend containerisation; Terraform (ECS Fargate + small RDS + Budget alarm) — optional deploy test; performance harness |
| **P3** | FastAPI backend (devices, registry, settings), OIDC validation, per-user isolation, secret-shape rejection; ZAP baseline; Guest zero-traffic test |
| **P2** | Guest ⇄ Enterprise flow; Core-crash recovery UX; empty/error/offline states; E2E suite (Playwright); a11y pass |

**MVP FREEZE at end of Week 4:** all P0 tests green on 3 OSes; NFR-101/102 measured; demo script (§6) passes. *Tests:* TC-BE-01..05, 07, 09, TC-UI-09, 10, TC-PERF-01..04, TC-PLT-01.

### Week 5 — A2A (P1 scope)

| Role | Tasks |
| --- | --- |
| **P1** | A2A SDK integration; Agent Card resolver/validator (v1.0); LangGraph delegation node; `ContextIsolationBridge` (minimal context) |
| **P3** | Workload attestation manager (short-lived signed tokens, `aud`, `jti` replay cache); card signature verification; read-only sandbox enforcement; Lab: `lab-peer-bad-card`, `lab-peer-replay` |
| **P2** | Delegation graph (D3/Canvas) with trust indicators; Agent Card viewer; unverified-agent warning UX |

**Exit:** verified agent delegation works; unverified agents are read-only; tampering rejected. *Tests:* TC-A2A-01..08.

### Week 6 — Harden & ship

| Role | Tasks |
| --- | --- |
| **P3** | Full security audit against the threat model; pentest (ZAP full scan, manual attack scenarios, fuzzing of validators/parsers); fix + regression tests; final threat-model review |
| **P1** | Performance tuning vs NFRs; optional AWS deployment test then `terraform destroy`; release notes; SBOM |
| **P2** | `electron-builder` packages for Windows/macOS/Linux; install tests; final UI polish; demo recording |
| **All** | Update project report + slides; guide review; rehearse demo |

**Exit (release):** see Test_Cases §10 — all P0+P1 green, no open High/Critical, every threat has a test or documented residual risk.

## 4. Milestone & validation matrix

| Milestone | Week | Focus | Validation |
| --- | --- | --- | --- |
| M1 | 1 | Foundations, Vault, shell | Zero plaintext secrets on disk (TC-VAULT-05 baseline); CI gate live |
| M2 | 2 | OAuth 2.1 + PKCE + discovery | 100 % PKCE S256; all auth attacks rejected |
| M3 | 3 | MCP transports + Policy Engine | Poisoned/changed tools blocked; no approval bypass |
| M4 | 4 | Agent + backend (**MVP**) | NFR-101/102 met; Guest zero backend traffic; demo passes |
| M5 | 5 | A2A | No context leakage; tamper detection |
| M6 | 6 | Hardening + release | Zero open High/Critical; guide approval |

## 5. Agent task cards

A **task card** is the unit of work handed to a coding agent. Template:

```text
ID:         <area>-<nn>               Owner role: P1|P2|P3        Week: n
Goal:       one sentence
Requirements: FR-/NFR- IDs                Threats: T- IDs
Files allowed to change: explicit paths (protected paths flagged)
Tests to write FIRST: TC- IDs
Security Gate items: which checklist lines are most relevant
Out of scope: what the agent must not touch
Done when: observable behaviour + checks green
```

Example (Week 2):

```text
ID: auth-03                 Owner: P3                 Week: 2
Goal: Reject authorization servers that do not advertise S256.
Requirements: FR-104, FR-105   Threats: T-01
Files allowed: services/core/core/auth/pkce_policy.py, services/core/tests/auth/
Protected path touched: yes (auth/) -> P3 review required
Tests first: TC-AUTH-02, TC-AUTH-03 (use tests/fixtures/security-lab/lab-as-no-pkce)
Security Gate: no browser opened on reject; nothing written to Vault; error code SEC_ERR_PKCE_UNSUPPORTED
Out of scope: UI changes, refresh logic
Done when: tests green, gate green, human review approved
```

Each week's task cards are created at the start of the week from §3 and stored in `docs/tasks/week-N/` (one file per card).

## 6. Demo script (final presentation)

| # | Scenario | What the audience sees | Proves |
| --- | --- | --- | --- |
| D1 | **Guest quick start** | Launch → Guest → add local server → run tool | NFR-402; Guest works offline |
| D2 | **Secure login** | Remote server → PRM → PKCE login → token in OS keychain; inspector shows steps | FR-102/103; KPI-SEC-02 |
| D3 | **Reject non-PKCE server** | `lab-as-no-pkce` → clear `SEC_ERR_PKCE_UNSUPPORTED` | FR-104 |
| D4 | **Mix-up & wrong audience** | `lab-as-mixup` / `lab-as-wrong-aud` rejected | FR-106/107 |
| D5 | **Tool poisoning & rug pull** | Poisoned tool blocked; altered tool flips to `SUSPECT_SCHEMA` | FR-303/306 |
| D6 | **Human approval** | Agent requests sensitive tool → exact-args dialog → deny → `ERR_USER_DENIED` | FR-503 |
| D7 | **No plaintext secrets** | Scan of disk/logs finds no canaries | NFR-201 |
| D8 | **Guest zero traffic** | Network capture shows nothing to backend; then Enterprise sync shows settings only | FR-601/602 |
| D9 | **Delegation (Phase 2)** | Verified agent delegated; unverified agent is read-only; replayed token rejected | FR-402…404 |
| D10 | **Resilience** | Kill STDIO server / network → recovery within 2 s / `DEGRADED` after 3 | FR-305/308 |

## 7. Risks & contingencies

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| Spec drift (MCP/A2A/OAuth) | M | M | Pin in Week 1; adapter layer; contract tests |
| Agent output looks right but is insecure | M | H | Tests-first, Security Gate, protected-path human review, threat-model updates |
| Merge conflicts from parallel agents | H | L | Module ownership; one card ↔ one branch/worktree; small PRs; rebase daily |
| Cross-OS keyring/packaging issues | M | M | CI matrix from Week 1; fallback vault |
| Electron + sidecar packaging complexity | M | M | Spike in Week 1 (spawn bundled Python via PyInstaller or embedded runtime); decision recorded as ADR |
| LLM provider costs/rate limits | L | M | Deterministic fake LLM for CI; configurable provider for demo |
| Scope creep | H | H | MVP freeze; cut list below |

## 8. Cut list (drop in this order if behind)

1. Optional AWS deployment test (compose remains the demo target).
2. Audit upload (FR-603) and device registry polish (FR-605).
3. Step-up authorization (FR-110), vault auto-lock (FR-205), deep-link hardening (TC-UI-06).
4. Packaging for the two non-primary OSes (keep CI smoke tests).
5. A2A gRPC/REST bindings (JSON-RPC only is already the plan).

**Never cut:** PKCE/audience/iss enforcement, SSRF guard, Vault, Policy Engine, schema hashing, Security Gate.

## 9. Phase 3 roadmap (documented only)

| Item | Notes |
| --- | --- |
| Remote-only web thin client (PWA) | Reuses backend + remote MCP flows; no STDIO, no local keychain; tokens held server-side or in memory only |
| Mobile thin client | Same remote-only scope |
| Paired relay to desktop-local tools | End-to-end-encrypted relay; **needs its own threat model** before any build |
| Enterprise-Managed Authorization, OAuth client-credentials extensions | Align with stable MCP extensions |
| MCP Apps / Tasks extensions | Evaluate after the core is stable |

## 10. Infrastructure checklist (free-tier-first)

- [ ] `docker compose up` brings up backend + PostgreSQL + Keycloak locally.
- [ ] AWS (optional): two standalone new accounts; **not** joined to any AWS Organization/Control Tower; Budget alarm set on day one; no NAT gateway; Terraform `apply` only for the test/demo window, then `destroy`.
- [ ] GitHub: branch protection, CODEOWNERS, Dependabot/audit alerts, secret scanning enabled.
