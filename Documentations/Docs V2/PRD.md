# Product Requirements Document (PRD) — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible Agent-to-Agent (A2A) Interoperability
**Document version:** 2.0 (supersedes `Docs V1/PRD.md`)

---

## 1. Executive summary

AI applications such as Claude Desktop, Cursor and VS Code Copilot each ship their own MCP runtime. Users repeat authentication, paste API keys into plaintext config files, and have no single place to see or control what a tool is allowed to do.

This product is a **secure, desktop-first MCP client**: one app that handles OAuth 2.1 + PKCE, keeps credentials in the operating system's secure storage, manages local (STDIO) and remote (Streamable HTTP) MCP sessions, blocks poisoned or changed tools, asks a human before sensitive actions, and — in Phase 2 — delegates work to other agents over A2A with workload attestation.

Think of it as **a password manager and a security guard for AI tools**, with a live window onto the protocol.

### 1.1 Project identity

| Item | Details |
| --- | --- |
| Institution | KJEI's K J College of Engineering & Management Research, Pune |
| Department | Computer Engineering |
| University | Savitribai Phule Pune University |
| Academic year | 2026–2027 |
| Team | Om Ravindra Apar (03), Divya Changedia (17), Falguni Sharma (30), Somnath Jamadar (50) |
| Guide | Dr. N.J. Kulkarni |

### 1.2 What changed from V1 (product level)

1. **Desktop first.** Electron app on Windows/macOS/Linux; web and mobile follow as *remote-only thin clients* (Phase 3).
2. **Current protocols.** MCP 2026-07-28 and A2A v1.0 instead of the 2025-era revisions V1 assumed.
3. **Enforcement in code.** A Policy Engine, not prompt wording, decides what tools may run.
4. **Free-tier-first delivery.** `docker compose` demo; AWS optional.
5. **6-week agent-assisted plan** (4 weeks MVP + 2 weeks extension/hardening) governed by `AGENTS.md`.

---

## 2. Problem statement & evidence

| Finding | Source (as cited in V1) |
| --- | --- |
| ~40.55 % of remote MCP servers operate without authentication | Zhou et al. (2026) |
| Every tested OAuth-based remote MCP implementation had at least one critical authorization flaw (reworded from V1's "100 % … contained critical flaws" for accuracy) | Zhou et al. (2026) |
| 66 % code smells and 14.4 % bug patterns in public MCP repositories | Hasan et al. (2025) |
| Clients remain vulnerable to tool-poisoning attacks | Huang et al. (2026) |

> **Action for the report team:** re-verify each citation and its exact wording against the source paper before final submission. The MCP specification itself has evolved since these papers (e.g. HTTP+SSE deprecation, CIMD, `iss` validation); the *Related Work* section should say so.

### Key problems

1. **Credential fragmentation** — every host app re-implements login and stores secrets its own way.
2. **Plaintext secrets** — API keys and tokens in JSON config files.
3. **Weak OAuth/PKCE handling** — missing audience binding, mix-up attacks, no PKCE checks.
4. **No tool governance** — no per-tool policy, no change detection, no human-in-the-loop standard.
5. **No safe agent delegation story** — A2A adoption is growing without a client-side trust model.

---

## 3. Goals, non-goals and scope

### 3.1 Goals

| # | Goal | Phase |
| --- | --- | --- |
| G1 | Cross-platform **desktop** client (Windows, macOS, Linux) | 1 |
| G2 | Hardware-backed/OS-keyring credential vault with encrypted fallback | 1 |
| G3 | Reliable STDIO and Streamable HTTP MCP sessions | 1 |
| G4 | Strict OAuth 2.1 + PKCE (S256) + PRM + audience binding | 1 |
| G5 | Tool-schema validation, change detection and Policy Engine with human approval | 1 |
| G6 | Secure A2A delegation with Agent Cards and workload attestation | 2 |
| G7 | Remote-only web and mobile thin clients | 3 (documented) |

### 3.2 In scope (built within the 6-week plan)

OAuth 2.1 + PKCE (S256) · RFC 9728 PRM · RFC 8414 · RFC 8707 · RFC 9207 · CIMD/pre-registered/DCR client identification · OS keyrings + SQLCipher/Argon2id/AES-256-GCM fallback · STDIO isolation · Streamable HTTP · tool schema validation and hash pinning · Policy Engine + approvals · LangGraph agent · FastAPI backend (docker compose; optional AWS) · A2A v1.0 Agent Cards, delegation, attestation · Security Gate on every feature.

### 3.3 Out of scope

Custom identity providers · legacy OAuth grants · raw binary execution outside the sandbox · web/mobile implementation (Phase 3) · paired relay to desktop tools (Phase 3, needs own threat model).

---

## 4. User personas

| Persona | Pain | How the product helps |
| --- | --- | --- |
| **Alex — Enterprise AI developer** | Re-authenticates in every AI tool; secrets scattered in config files | Sign in once; tokens live in the OS keychain; see every call in the inspector |
| **Maya — Privacy-conscious developer** | Wants offline work with no accounts and no telemetry | Guest mode: local STDIO tools, **zero backend calls**, local-only logs |
| **Agent Alpha — Autonomous agent** | Needs to delegate subtasks safely | Verified Agent Cards, attestation, minimal-context delegation, read-only sandbox when unverified |
| **Sam — Security reviewer (new)** | Needs evidence the client is safe | Tamper-evident audit log, threat model, repeatable security tests |

---

## 5. Key user journeys

1. **Guest quick start** — launch → Guest → add a local STDIO server → see its tools → run one (approval if needed). Target: ≤ 3 interactions (NFR-402).
2. **Connect a protected remote server** — add URL → 401 + PRM discovery → AS check (S256, issuer) → browser login → token stored in keychain → tools listed.
3. **Reject an unsafe server** — AS without PKCE S256 → clear error `SEC_ERR_PKCE_UNSUPPORTED`; nothing stored.
4. **Poisoned or changed tool** — schema fails validation or hash changes → tool marked `SUSPECT_SCHEMA` → blocked until the user reviews.
5. **Human approval** — agent requests a sensitive tool → dialog with exact arguments → approve/deny → decision audited.
6. **Enterprise upgrade** — Guest → sign in (OIDC) → settings/registry sync begins; secrets never leave the device.
7. **Delegate to a peer agent (Phase 2)** — discover Agent Card → verify → delegate minimal context → see the delegation graph; unverified agents are read-only.

---

## 6. Success metrics (KPIs)

| Domain | KPI | Target | Verified by |
| --- | --- | --- | --- |
| Security | KPI-SEC-01 | 0 unauthenticated or non-PKCE remote authorizations performed | TC-AUTH-* |
| Security | KPI-SEC-02 | 100 % of OAuth flows use PKCE S256 | TC-AUTH-01..04 |
| Security | KPI-SEC-03 | Zero plaintext credentials on disk/logs after the full suite | TC-VAULT-05 |
| Security | KPI-SEC-04 | 0 open High/Critical findings at release | Security Gate |
| Performance | KPI-PERF-01 | Local overhead p95 ≤ 150 ms (NFR-101) | TC-PERF-01 |
| Performance | KPI-PERF-02 | Remote first-list p95 ≤ 350 ms (NFR-102) | TC-PERF-02 |
| Reliability | KPI-REL-01 | Recovery ≤ 2 s (NFR-301) | TC-MCP-09 |
| Platform | KPI-PLT-01 | Feature parity on Windows/macOS/Linux builds | TC-PLT-* |
| Process | KPI-PRC-01 | 100 % of feature PRs pass the Security Gate | CI |

---

## 7. Release plan summary

| Phase | Weeks | Outcome |
| --- | --- | --- |
| Phase 1 — Core MVP | 1–4 | Secure desktop client: vault, OAuth+PKCE, MCP transports, Policy Engine, agent, inspector, compose backend |
| Phase 2 — Extension & hardening | 5–6 | A2A delegation + attestation, full security audit/pentest, packaging, final demo |
| Phase 3 — Future | after | Remote-only web/mobile, paired relay, enterprise extensions |

Details: [Implementation_Plan.md](Implementation_Plan.md).

## 8. Risks (product level)

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Specs change mid-project | Rework | Pin versions in Week 1; adapter layer; contract tests |
| 6-week plan too aggressive | Missed scope | Hard MVP freeze end of Week 4; P1/P2 items droppable without breaking the demo |
| Agent-written code introduces vulnerabilities | Security regression | `AGENTS.md` rules, protected paths, human review, Security Gate |
| Cross-platform keyring differences | Bugs on one OS | CI matrix on all three OSes; fallback vault |
| Cloud cost surprise | Money | Compose-first; AWS standalone accounts with Budget alarms; Terraform destroy |
