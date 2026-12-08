# Team Roles, Technical Stack & Responsibility Matrix — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/Team_Roles.md`)
**Principle:** roles and ownership are **kept as in V1**. Only (a) the stack is updated to the decisions in the [Decision Log](Architecture_Decision_Log.md), (b) V2-new modules are given a *proposed* owner, and (c) the schedule is compressed to 6 weeks.

---

## 1. Team composition

**Institution:** KJEI's K J College of Engineering & Management Research, Pune
**Department:** Computer Engineering (SPPU) · **Academic Year:** 2026–2027 · **Guide:** Dr. N.J. Kulkarni

| Member | Roll |
| --- | --- |
| Om Ravindra Apar | 03 |
| Divya Changedia | 17 |
| Falguni Sharma | 30 |
| Somnath Jamadar | 50 |

> **Open item (inherited from V1):** V1 defines **three** engineering roles for **four** members and does not map names to roles. This document keeps V1 as-is. The team should record the name-to-role mapping (and what the fourth member owns) here before Week 1 starts, so CODEOWNERS and the RACI below can name real people.
>
> | Role | Assigned member(s) |
> | --- | --- |
> | Person 1 — AI / ML / MLOps lead | _to be filled by team_ |
> | Person 2 — Full-stack client engineer | _to be filled by team_ |
> | Person 3 — Backend & security engineer | _to be filled by team_ |
> | Fourth member | _to be filled by team_ |

## 2. Person 1 — AI / ML / MLOps lead

**Stack:** Python 3.11+, AsyncIO, LangGraph, LangChain Core, Pydantic, Python MCP SDK, A2A SDK, Docker, docker compose (AWS ECS/ALB/ECR/CloudWatch + Terraform — optional), PyTest.

**Responsibilities (V1, unchanged):** AgentExecutionEngine · MCP transports · FastAPI containerisation & deployment · Phase 2 A2A delegation architecture.
**V2 additions to the same area:** spec pinning (Week 1), Streamable HTTP + version negotiation, performance harness, `docker compose`/Terraform packaging.

## 3. Person 2 — Full-stack client engineer (UI & systems)

**Stack:** **Electron**, React, TypeScript (strict), Tailwind CSS, D3.js/Canvas, SQLCipher, Argon2id, AES-256-GCM, OS keychain APIs, Playwright, electron-builder.
*(V1 listed "Electron / Tauri / Flutter" — resolved to Electron, ADR-001.)*

**Responsibilities (V1, unchanged):** cross-platform UI · SecureKeyringVault · SQLCipher fallback · human approval dialogs · telemetry dashboard.
**V2 additions:** Electron hardening, Core supervisor and IPC bridge, delegation graph UI, desktop packaging.

## 4. Person 3 — Backend & security engineer

**Stack:** FastAPI, Pydantic, HTTPX, PostgreSQL, Keycloak, OAuth 2.1 / PKCE, `cryptography`, OWASP ZAP, Bandit, Semgrep, gitleaks, Trivy.
*(V1's Redis is dropped from the MVP, ADR-012.)*

**Responsibilities (V1, unchanged):** AuthManager · OAuth 2.1 & PKCE · RFC 9728 PRM parser · tool schema validation · FastAPI backend · token audience enforcement.
**V2 additions:** Policy Engine, audit log, SSRF guard, Security Gate CI, threat-model upkeep, workload attestation, penetration testing.

## 5. RACI matrix

**A/R** accountable & responsible · **S** support · **C** consulted · **I** informed. Rows marked ★ are V2-new (owner *proposed*; confirm in review).

| Activity | P1 | P2 | P3 |
| --- | --- | --- | --- |
| UI shell | C | A/R | I |
| SecureKeyringVault | I | A/R | S |
| SQLCipher fallback vault | I | A/R | S |
| OAuth & PKCE | S | C | A/R |
| PRM / AS discovery | S | C | A/R |
| MCP SDK integration & transports | A/R | S | S |
| LangGraph engine | A/R | C | I |
| FastAPI backend & containerisation | A/R | S | S |
| FastAPI backend implementation | S | I | A/R |
| Tool schema validation | C | S | A/R |
| A2A integration | A/R | S | S |
| ★ Policy Engine | C | C | A/R |
| ★ Audit log (hash chain) | I | C | A/R |
| ★ Core ↔ Shell IPC contract (`packages/protocol`) | A/R | A/R | C |
| ★ Electron hardening | I | A/R | C |
| ★ Security Gate CI + CODEOWNERS | S | S | A/R |
| ★ Threat model upkeep | S | S | A/R |
| ★ Spec pinning & contract tests | A/R | I | S |
| ★ Performance harness | A/R | S | I |
| ★ Workload attestation | S | I | A/R |
| ★ Packaging (electron-builder) | S | A/R | I |
| ★ `AGENTS.md` maintenance | A/R | C | C |

> Two roles share "A/R" for the IPC contract because it is the interface between P1's Core and P2's Shell; a change needs both approvals (CODEOWNERS).

## 6. Milestone ownership (6 weeks)

```text
Week 1  P1: specs, monorepo, compose skeleton   P2: Electron shell, supervisor, keyring   P3: CI + Security Gate, PKCE/SSRF utils
Week 2  P1: Core API, STDIO, audit              P2: fallback vault, auth UI               P3: AuthManager + Security Lab (auth)
Week 3  P1: Streamable HTTP, negotiation        P2: approvals, tool explorer, inspector   P3: validation, Policy Engine, Lab (tools)
Week 4  P1: LangGraph agent, Terraform, perf    P2: Guest/Enterprise UX, E2E, a11y        P3: FastAPI backend, OIDC, ZAP   -> MVP FREEZE
Week 5  P1: A2A, delegation, isolation          P2: delegation graph UI                   P3: attestation, signature, sandbox
Week 6  P1: performance, release, AWS test      P2: packaging (3 OS), polish              P3: audit + pentest + fixes
```

Details: [Implementation_Plan.md](Implementation_Plan.md).

## 7. Cross-team interfaces

| Interface | Provider ↔ Consumer | Contract |
| --- | --- | --- |
| **AuthManager ↔ SecureKeyringVault** | P3 ↔ P2 | `Vault` protocol (`put/get/delete/status`); AuthManager stores tokens and receives aliases |
| **MCPSessionEngine ↔ Policy Engine ↔ AgentExecutionEngine** | P1 ↔ P3 ↔ P1 | Agent proposes calls; Policy Engine decides; MCP engine executes only Policy-approved calls; validated tool definitions flow the other way |
| **Shell ↔ Core** | P2 ↔ P1 | Core API (JSON-RPC over local pipe), schemas in `packages/protocol`; **no secrets in any response** |
| **Client ↔ FastAPI backend** | P1/P3 ↔ P2 | HTTPS REST + OpenAPI; OIDC bearer; Pydantic validation; settings/registry only; Guest never calls |

## 8. Working with coding agents (all roles)

- Each member drives **Claude Code and/or Codex** under the root `AGENTS.md`.
- Agents open PRs but **never merge**; humans review and merge.
- Protected paths need the owning role's approval (see CODEOWNERS).
- Humans own design decisions and security judgement; agents own first drafts and test scaffolding.
