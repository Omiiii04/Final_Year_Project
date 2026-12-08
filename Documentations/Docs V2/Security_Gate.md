# Security Rules & Per-Feature Security Gate — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/Operational_Security_Rules.md`; adds the per-feature gate)
**Related:** [Threat Model](Threat_Model.md) · [SRS](SRS.md) · [Test Cases](Test_Cases.md) · `/AGENTS.md` · `/.github/pull_request_template.md`

---

## Part A — Security rules

Mandatory constraints for every module (Core, Shell, Backend). Severity indicates the finding level if the rule is violated.

| Rule | Area | Requirement (summary) | Severity | Main tests |
| --- | --- | --- | --- | --- |
| **SEC-RULE-01** | Authorization | OAuth 2.1 Authorization Code flow MUST use PKCE with **S256**. Reject servers whose metadata lacks `S256` (`SEC_ERR_PKCE_UNSUPPORTED`). Legacy grants prohibited. | Critical | TC-AUTH-01..04 |
| **SEC-RULE-02** | Identity & scope binding | Use RFC 8707 `resource`; validate token audience vs target server; validate `iss` (RFC 9207) before redeeming codes; **never** forward a token to another server (no passthrough). | High | TC-AUTH-05..07 |
| **SEC-RULE-03** | Secret storage | Secrets never stored unencrypted. Allowed stores: macOS Keychain, Windows Credential Manager/DPAPI, Linux Secret Service, or the encrypted fallback (SQLCipher DB keyed via Argon2id **plus** per-record AES-256-GCM). Non-compliant storage fails the build/test. | Critical | TC-VAULT-01..07 |
| **SEC-RULE-04** | Tool safety | Validate every MCP tool (JSON Schema + heuristics); pin SHA-256 schema hash; changes ⇒ `SUSPECT_SCHEMA` + re-approval; treat tool output as untrusted data. | High | TC-MCP-03..07 |
| **SEC-RULE-05** | STDIO isolation | Fully qualified executable path; reject shell metacharacters, `..`, relative paths; no shell; scrubbed environment. | High *(was Medium in V1; raised because it is local code execution)* | TC-MCP-01, 02 |
| **SEC-RULE-06** | A2A | Validate Agent Cards (and signatures when present); require attestation; restrict unverified agents to read-only sandbox; minimal-context delegation. | High | TC-A2A-* |
| **SEC-RULE-07** *(new)* | SSRF & discovery | Every discovered URL (PRM, AS metadata, redirects) passes the SSRF guard: HTTPS, public IPs only, connect to the validated IP, redirect/size/time limits. | High | TC-AUTH-08 |
| **SEC-RULE-08** *(new)* | Policy enforcement | All tool calls go through the Policy Engine; decisions never depend on LLM text; approvals bound to exact arguments. | Critical | TC-POL-* |
| **SEC-RULE-09** *(new)* | Shell hardening | contextIsolation, sandbox, no Node in renderer, strict CSP, typed IPC allow-list, no secrets in the Shell. | High | TC-UI-01..05 |
| **SEC-RULE-10** *(new)* | Supply chain & agents | Pinned/locked dependencies, audited in CI; new dependency ⇒ ADR note; coding agents follow `AGENTS.md` and never merge. | High | TC-SUP-* |

### Severity definitions

| Severity | Meaning | Gate behaviour |
| --- | --- | --- |
| **Critical** | Direct credential exposure, auth bypass, arbitrary code execution | **Blocks merge/release** |
| **High** | Exploitable weakness with significant impact | **Blocks merge/release** |
| **Medium** | Weakness requiring unusual conditions | Must be triaged within the week; advisory in CI |
| **Low / Info** | Hardening suggestions | Advisory |

---

## Part B — Development governance (carried over from V1, refined)

| Topic | Rule |
| --- | --- |
| Async | All network and IPC operations use `async/await`; no blocking I/O on the event loop. |
| Errors | No silent exception suppression; structured JSON logs; stable error codes (SRS §7). |
| Typing | TypeScript `strict`; Python type-checked (mypy strict on `core`). |
| Crypto | Audited libraries only (`cryptography`, `argon2-cffi`, SQLCipher); no custom primitives; unique nonces; constant-time comparisons. |
| Logging | All logs, inspector frames and crash reports pass the redaction filter; audit entries are hash-chained. |
| Containers | Multi-stage builds, `python:3.11-slim`, non-root, read-only root FS, explicit CPU/memory limits, health checks. |
| Cloud (optional) | Least-privilege IAM roles; Budget alarm; no NAT gateway; `terraform destroy` after use. |

---

## Part C — The per-feature Security Gate

**Applies to every feature PR** — including PRs written by coding agents. It is part of the Definition of Done (Implementation Plan §2.2).

### C.1 The checklist (copied into the PR template)

Mark each item ✅ done, ➖ not applicable (give a reason), or ❌ (blocks merge).

**1. Traceability**
- [ ] Requirement IDs (FR/NFR) listed.
- [ ] Threat IDs (T-xx) reviewed; threat-model rows added/updated for new attack surface.

**2. Secrets & data**
- [ ] No secrets, tokens, keys or real credentials in code, tests, fixtures, logs or docs (canary strings only).
- [ ] Secrets handled only via the Vault; Shell/renderer receives aliases only.
- [ ] New logs/inspector output pass the redaction filter.

**3. Input & network**
- [ ] All external input (network, files, tool definitions/outputs, IPC, CLI args) is validated against a schema.
- [ ] Any new outbound fetch goes through the SSRF guard; TLS verification is on; no insecure switches.
- [ ] No token is sent to a server other than the one it was issued for.

**4. AuthN/Z & policy**
- [ ] Tool calls reach transports **only** via the Policy Engine; no new bypass path.
- [ ] Approval prompts show exact arguments; approvals are single-use and argument-bound.
- [ ] Any OAuth change keeps PKCE S256, `resource`, `iss` and audience checks intact.

**5. Shell & IPC**
- [ ] No new IPC channel without allow-list entry, sender validation and argument schema.
- [ ] No Node/privileged API exposed to the renderer; CSP unchanged or stricter.

**6. Cryptography**
- [ ] No custom crypto; unique nonces; AAD used for GCM; constant-time comparisons for secrets/hashes.

**7. Errors & audit**
- [ ] No silent exception suppression; stable error codes used.
- [ ] Security-relevant decisions are written to the audit log.

**8. Dependencies**
- [ ] No new dependency, or ADR note added (purpose, licence, maintenance, alternatives); versions pinned; lockfile updated; not a very recently published release.

**9. Tests**
- [ ] Attack/negative tests written **first** and passing (listed with TC-IDs).
- [ ] Coverage thresholds met for security-critical modules (≥ 90 % line, ≥ 80 % branch).

**10. Provenance**
- [ ] Authoring agent(s) named (Claude Code / Codex / human); a human reviewed the full diff.
- [ ] Protected paths touched? Owning role approved (CODEOWNERS).

### C.2 Automated checks (all free)

| Job | Tool | Scope | Blocks merge when |
| --- | --- | --- | --- |
| Secret scan | gitleaks | Full history of the PR | **Any** finding |
| Python SAST | Bandit | `services/` | High severity (any confidence) |
| Multi-language SAST | Semgrep (OWASP, Python, TypeScript, Electron rulesets) | Repo | Severity ERROR |
| Python deps | pip-audit | Lockfiles | High/Critical with a fix available |
| JS deps | `npm audit --audit-level=high` | `apps/desktop`, `packages/` | High/Critical |
| Container / FS | Trivy | Dockerfiles, images, repo | HIGH/CRITICAL (fixed) |
| DAST | OWASP ZAP baseline | `docker compose` backend | High alerts |
| Architecture rules | import-linter | `core.agent` must not import `core.mcp` transports | Violation |
| Electron hardening | Test asserting `webPreferences`/fuses/CSP | `apps/desktop` | Any assertion fails |
| Tests & coverage | pytest, Vitest, Playwright | Per module | Failure or threshold miss |
| SBOM & licences | Syft/CycloneDX + licence checker | Release builds | Incompatible licence |
| Checklist present | PR-body check | Every PR | Checklist missing/incomplete (❌ items) |

> The reference workflow is `.github/workflows/security-gate.yml` (scaffold). Jobs for code that does not exist yet are skipped automatically and become active as the corresponding folders appear.

### C.3 Branch protection & code ownership

- `main`: PR required, ≥ 1 human approval, required status checks, no force-push, linear history.
- **Protected paths** (owner review mandatory): `services/core/core/auth/`, `services/core/core/vault/`, `services/core/core/policy/`, `packages/protocol/`, `.github/`, `AGENTS.md`, `Documentations/Docs V2/Security_Gate.md`.
- Agents cannot approve or merge their own PRs.

### C.4 Waivers

A High/Critical finding may be waived only by a written entry in `docs/security/waivers.md` with: finding ID, rationale, compensating control, expiry date (≤ 14 days), approving reviewer (P3) and the guide's visibility. Waivers do not apply to secrets findings.

---

## Part D — Release gate (end of Week 6)

- [ ] All P0 + P1 tests green on Windows, macOS, Linux.
- [ ] Zero open High/Critical findings (or valid, unexpired waivers).
- [ ] Every threat T-01…T-44 has a passing test or a documented residual risk.
- [ ] Penetration-test report and fixes with regression tests attached.
- [ ] SBOM generated; licence check clean.
- [ ] Secret scan of the release artifacts and the app-data directory finds zero canaries.
- [ ] Threat model reviewed and signed off; guide approval recorded.

## Part E — Incident / finding handling during the project

1. Reproduce with a failing test.
2. Fix on a branch; add a regression test.
3. Add/adjust the threat-model row.
4. Record in `docs/security/findings.md` (ID, severity, fix commit, test ID).
