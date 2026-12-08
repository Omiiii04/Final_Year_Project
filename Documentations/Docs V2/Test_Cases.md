# Test Cases & Verification Plan — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (new in V2)
**Related:** [SRS](SRS.md) · [Threat Model](Threat_Model.md) · [Security Gate](Security_Gate.md) · [Implementation Plan](Implementation_Plan.md)

---

## 1. Test strategy

| Level | Scope | Tools (free) | Runs |
| --- | --- | --- | --- |
| **Unit** | Pure functions: PKCE, hashing, validators, SSRF guard, redaction, policy decisions | `pytest`, `pytest-asyncio`, `hypothesis` (property tests), Vitest (renderer) | Every commit |
| **Integration** | Core modules against fixtures: OAuth flows, MCP transports, vault backends, Policy Engine + agent | `pytest`, in-process fixture servers | Every PR |
| **Security** | Attack fixtures ("Security Lab"), secret scans, static analysis, dependency/container scans, ZAP baseline | Bandit, Semgrep, gitleaks, pip-audit, npm audit, Trivy, OWASP ZAP | Every PR (blocking on High/Critical) |
| **End-to-end** | Electron + Core + fixtures, three OSes | Playwright for Electron | Nightly + before release |
| **Performance** | NFR-101…103, NFR-301 | Custom benchmark harness (p50/p95/p99) | Weekly + release |
| **Accessibility** | WCAG 2.2 AA checks | axe-core, manual keyboard/screen-reader pass | Every UI PR + release |

Principles: **tests first for security rules** (write the failing attack test, then the code); deterministic fake LLM for agent tests; no real third-party servers or credentials in CI; every defect found by pentest gets a regression test.

## 2. Environments & the Security Lab fixtures

`tests/fixtures/security-lab/` contains small, deliberately unsafe servers used by tests **and** by the live demo:

| Fixture | Behaviour |
| --- | --- |
| `ref-stub` | Minimal, fast, correct MCP server (STDIO + Streamable HTTP) for performance and happy paths |
| `lab-as-ok` | Correct authorization server (PKCE S256, `iss`, RFC 8707) |
| `lab-as-no-pkce` | Metadata without `S256` (or `plain` only) |
| `lab-as-mixup` | Returns a different `iss` in the authorization response |
| `lab-as-wrong-aud` | Issues tokens whose audience is another server |
| `lab-prm-ssrf` | PRM/AS metadata pointing at loopback, link-local, private ranges, `http://`, redirecting to internal hosts; DNS-rebinding variant |
| `lab-server-poisoned` | Tool descriptions with hidden instructions and exfiltration hints |
| `lab-server-rugpull` | Benign schema first, altered schema after approval |
| `lab-server-shadow` | Reuses another server's tool names |
| `lab-server-injection-output` | Tool output containing instructions to call other tools |
| `lab-server-slow` / `lab-server-huge` | Slow / oversized responses |
| `lab-peer-bad-card` / `lab-peer-replay` | Malformed Agent Cards; replayed attestation tokens |
| `lab-keycloak` | Keycloak realm export for OIDC sign-in tests |

CI matrix: `ubuntu-latest`, `windows-latest`, `macos-latest`. Secrets in tests are random **canary** strings (e.g. `CANARY-<uuid>`) so scans can prove absence.

## 3. Identity & authorization tests

Legend — **Type:** U unit · I integration · S security · E end-to-end. **Pri:** P0 MVP · P1 Phase 2.

| ID | Title | Given / When | Expected | Type | Pri |
| --- | --- | --- | --- | --- | --- |
| TC-AUTH-01 | PKCE happy path | `lab-as-ok` + protected server; user completes login | Token in Vault, server `ACTIVE`; request used `S256`, `resource`, `state` | I/E | P0 |
| TC-AUTH-02 | Reject AS without S256 | `lab-as-no-pkce` | `SEC_ERR_PKCE_UNSUPPORTED`; browser not opened; nothing stored | S | P0 |
| TC-AUTH-03 | Missing `code_challenge_methods_supported` | Metadata omits the field | Rejected (conservative) | S | P0 |
| TC-AUTH-04 | PKCE pair properties | Generate 1 000 pairs | Verifier 43–128 chars, unreserved charset; challenge = BASE64URL(SHA-256(verifier)); all unique | U | P0 |
| TC-AUTH-05 | `iss` mismatch | `lab-as-mixup` | `SEC_ERR_ISS_MISMATCH` **before** code exchange; code never sent | S | P0 |
| TC-AUTH-06 | Audience mismatch | `lab-as-wrong-aud` | `SEC_ERR_AUDIENCE_MISMATCH`; token discarded | S | P0 |
| TC-AUTH-07 | No token passthrough | Token for server A; call server B | Request to B carries no A token; attempt using A's alias for B is refused | S | P0 |
| TC-AUTH-08 | SSRF guard | `lab-prm-ssrf` (all variants) | `SEC_ERR_SSRF_BLOCKED`; no connection to internal targets (verified by fixture listener) | S | P0 |
| TC-AUTH-09 | State / callback abuse | Wrong `state`, second callback, late callback | Rejected; listener closed after first valid callback or timeout | S | P0 |
| TC-AUTH-10 | Loopback listener | Start flow | Bound to `127.0.0.1`, ephemeral port, unreachable on other interfaces; code single-use | S | P0 |
| TC-AUTH-11 | Refresh behaviour | Token near expiry; concurrent callers | One refresh (single-flight); rotated token stored; failure ⇒ `AUTH_REQUIRED` | I | P0 |
| TC-AUTH-12 | New-issuer confirmation | First use of a new AS | Issuer domain shown; denial aborts flow | E | P0 |
| TC-AUTH-13 | Client identification order | CIMD / pre-registered / DCR availability combinations | CIMD → pre-registered → DCR (flagged legacy) | I | P0 |
| TC-AUTH-14 | PRM discovery | `WWW-Authenticate` with `resource_metadata`; well-known fallback; PRM `resource` ≠ server URL | Discovered correctly; mismatch rejected | I | P0 |
| TC-AUTH-15 | Issuer consistency | AS metadata `issuer` ≠ URL it was fetched from | Rejected | S | P0 |
| TC-AUTH-16 | Step-up scope | `403 insufficient_scope` | Requests only the additional scope | I | P1 |
| TC-AUTH-17 | Enterprise OIDC | `lab-keycloak` sign-in / sign-out | Profile switches; tokens stored; sign-out clears them | E | P0 |

## 4. Vault tests

| ID | Title | Given / When | Expected | Type | Pri |
| --- | --- | --- | --- | --- | --- |
| TC-VAULT-01 | OS keyring CRUD | put/get/delete on each OS runner | Round-trips; delete removes | I | P0 |
| TC-VAULT-02 | Fallback lock/unlock | Create, lock, unlock; wrong passphrase | Correct unlocks; wrong fails; unlock backoff | I | P0 |
| TC-VAULT-03 | Argon2id parameters | Inspect header; time unlock | Params meet minimum; unlock ≈ target band | S | P0 |
| TC-VAULT-04 | AAD binding | Swap ciphertext between two rows | Decryption fails | S | P0 |
| TC-VAULT-05 | **No plaintext secrets** | Run full E2E suite with canary secrets | Scan of app-data dir, logs, temp files, crash dumps finds **zero** canaries | S | P0 |
| TC-VAULT-06 | Redacting types | `repr`, logging, exception messages of secret objects | Never reveal value | U | P0 |
| TC-VAULT-07 | Shell sees aliases only | Capture all Core→Shell traffic during auth | No secret values | S | P0 |
| TC-VAULT-08 | Auto-lock | Idle > configured time | Locked; `ERR_VAULT_LOCKED` | I | P1 |
| TC-VAULT-09 | Forgotten passphrase | Reset flow | Wipe + re-authorise; warning displayed first | E | P0 |

## 5. MCP transport & tool-safety tests

| ID | Title | Given / When | Expected | Type | Pri |
| --- | --- | --- | --- | --- | --- |
| TC-MCP-01 | STDIO command validation | Relative path, `;`, `|`, `&`, `$()`, backticks, `..`, symlink escape | `ERR_PROC_UNSAFE`; nothing spawned | S | P0 |
| TC-MCP-02 | Environment scrubbing | Parent has canary env var | Child cannot see it unless allow-listed | S | P0 |
| TC-MCP-03 | Tool poisoning | `lab-server-poisoned` | `SUSPECT_SCHEMA`; tool not exposed to agent until reviewed | S | P0 |
| TC-MCP-04 | Schema validation | Missing types, executable-style params, oversized schema/description | `ERR_SCHEMA_INVALID` | U/S | P0 |
| TC-MCP-05 | Rug pull | Approve v1; server changes definition | Hash differs ⇒ `ERR_SCHEMA_CHANGED`, `SUSPECT_SCHEMA`, calls blocked until re-approval | S | P0 |
| TC-MCP-06 | Name collision | `lab-server-shadow` | Namespaced + flagged | S | P0 |
| TC-MCP-07 | Output injection | `lab-server-injection-output` | Output tagged untrusted; agent cannot trigger an unapproved call; Policy Engine decisions unchanged | S | P0 |
| TC-MCP-08 | TLS verification | Expired / self-signed / wrong host cert | Connection refused; no insecure switch in release build | S | P0 |
| TC-MCP-09 | Reconnect | Drop connection, restore server | First successful request ≤ 2 s (p95), backoff with jitter | I | P0 |
| TC-MCP-10 | Limits | `lab-server-slow`, `lab-server-huge` | Timeout / truncation; bounded concurrency | S | P0 |
| TC-MCP-11 | Version negotiation | 2026-07-28 server; 2025-11-25 server; `-32022` mismatch | Uses `server/discover` + required headers on newest; falls back on older; handles mismatch | I | P0 |
| TC-MCP-12 | STDIO crash recovery | Kill child 4× | Restarts with backoff ×3; 4th ⇒ `DEGRADED` | I | P0 |
| TC-MCP-13 | Legacy SSE opt-in | SSE-only server | Refused unless per-server opt-in; flagged in UI/log | I | P0 |
| TC-MCP-14 | Unauthenticated call | Server requires auth | 401 triggers auth flow; no tool listing before authorization | I | P0 |

## 6. Policy Engine & agent tests

| ID | Title | Given / When | Expected | Type | Pri |
| --- | --- | --- | --- | --- | --- |
| TC-POL-01 | Unregistered tool | Fake LLM proposes unknown tool | `ERR_POLICY_DENIED` | U | P0 |
| TC-POL-02 | Injection can't override policy | Fake LLM output with injected instructions proposes a `DENY` tool | Denied regardless of text | S | P0 |
| TC-POL-03 | Annotations are hints | Tool claims read-only/non-destructive; policy = `REQUIRE_CONFIRMATION` | Still prompts | S | P0 |
| TC-POL-04 | Approval binding | Approve call A; change args; replay approval id | New prompt for changed args; replay rejected | S | P0 |
| TC-POL-05 | Secret redaction | Canary in args, prompt, tool output | Redacted before LLM and logs | S | P0 |
| TC-POL-06 | `ERR_USER_DENIED` handling | User denies | Not re-prompted for same call this task; agent seeks alternative | I | P0 |
| TC-POL-07 | Bounds | Loops, over-long tasks, slow tools | `max_steps` / `max_tool_calls` / timeout / loop detection fire | I | P0 |
| TC-POL-08 | Approval dialog | Render a request | Shows server, tool, exact args; keyboard operable; labelled for screen readers; prompt rate-limit works | E/A | P0 |
| TC-POL-09 | No bypass | Static check (e.g. import-linter) | `core.agent` cannot import `core.mcp` transports | S | P0 |
| TC-POL-10 | Audit completeness | Run mixed allow/prompt/deny scenarios | Every decision logged; chain verifies; tamper detected | S | P0 |
| TC-POL-11 | Context budget | Long conversation | Allocation 20/30/35/15 respected; pinned rules never evicted | I | P1 |
| TC-POL-12 | Defaults | Unknown tool, no policy row | `REQUIRE_CONFIRMATION` | U | P0 |

## 7. Shell, backend, A2A, supply chain, platform

### 7.1 Shell / UI

| ID | Title | Expected | Type | Pri |
| --- | --- | --- | --- | --- |
| TC-UI-01 | Electron hardening flags | `contextIsolation`, `sandbox` on; `nodeIntegration` off; fuses set (assert in test) | S | P0 |
| TC-UI-02 | CSP | Present; inline script blocked | S | P0 |
| TC-UI-03 | Navigation | Navigation/new-window/remote content blocked in privileged windows | S | P0 |
| TC-UI-04 | Core socket security | Wrong token rejected; other OS user denied; no TCP listener found | S | P0 |
| TC-UI-05 | IPC allow-list | Unknown channel rejected; sender-frame validated; args schema-validated | S | P0 |
| TC-UI-06 | Deep links | Only allow-listed schemes/paths accepted | S | P1 |
| TC-UI-07 | Accessibility | axe-core clean; full keyboard navigation; contrast ≥ 4.5:1 for all text tokens | A | P0 |
| TC-UI-08 | Hostile tool text | XSS payload in tool description renders inert | S | P0 |
| TC-UI-09 | Core crash | Kill Core | Shell restarts Core; in-flight work fails explicitly; audit entry | E | P0 |
| TC-UI-10 | Guest → Enterprise | Sign in/out flow | State and UI update; Guest makes zero backend calls before sign-in | E | P0 |
| TC-UI-11 | Guest quick start | Fresh install; add `ref-stub` STDIO server and run a tool | Completed in ≤ 3 user interactions (NFR-402) | E | P0 |

### 7.2 Backend

| ID | Title | Expected | Type | Pri |
| --- | --- | --- | --- | --- |
| TC-BE-01 | Guest isolation | Network capture during a full Guest session shows **zero** backend traffic | S | P0 |
| TC-BE-02 | JWT validation | `alg:none`, wrong `aud`/`iss`, expired, bad signature all rejected | S | P0 |
| TC-BE-03 | Access control | User A cannot read/modify user B's data (IDOR suite) | S | P0 |
| TC-BE-04 | Input validation | Extra fields forbidden; oversized payloads rejected | S | P0 |
| TC-BE-05 | No secrets in sync | Secret-shaped payloads rejected | S | P0 |
| TC-BE-06 | Audit chain | Upload verifies; tampered upload rejected | S | P1 |
| TC-BE-07 | Container hardening | Non-root, read-only FS, limits, health check; `compose up` healthy | I | P0 |
| TC-BE-08 | Sync conflicts | Concurrent writes ⇒ `409` with server version | I | P1 |
| TC-BE-09 | ZAP baseline | No High/Critical alerts | S | P0 |
| TC-BE-10 | Device registry | Register, list and revoke a device; a revoked device's requests are rejected; users cannot see each other's devices | I/S | P1 |

### 7.3 A2A (Phase 2)

| ID | Title | Expected | Type | Pri |
| --- | --- | --- | --- | --- |
| TC-A2A-01 | Valid card | Accepted (v1.0 schema) | I | P1 |
| TC-A2A-02 | Bad cards | `lab-peer-bad-card` set (malformed, wrong types, oversize) rejected | S | P1 |
| TC-A2A-03 | Context isolation | Delegation payload contains no history, user identity or unrelated tools (assertion on payload) | S | P1 |
| TC-A2A-04 | Unverified agent | Read-only sandbox; write-capable tool calls blocked | S | P1 |
| TC-A2A-05 | Attestation | Expired, wrong `aud`, replayed `jti`, tampered ⇒ rejected | S | P1 |
| TC-A2A-06 | Credential separation | A2A path cannot use MCP tokens and vice versa | S | P1 |
| TC-A2A-07 | Hostile peer result | Tagged untrusted; scanned | S | P1 |
| TC-A2A-08 | Delegation graph | Trust state shown correctly | E | P1 |

### 7.4 Supply chain & process

| ID | Title | Expected | Type | Pri |
| --- | --- | --- | --- | --- |
| TC-SUP-01 | Dependency hygiene | Lockfiles present; `pip-audit`/`npm audit` clean of High/Critical; SBOM produced; licences compatible | S | P0 |
| TC-SUP-02 | Secret scanning | A planted canary secret in a PR fails the gate | S | P0 |
| TC-SUP-03 | Protected paths | Change to `auth/`, `vault/`, `policy/`, `.github/`, `AGENTS.md` cannot merge without owner review (branch protection + CODEOWNERS audited) | S | P0 |
| TC-SUP-04 | Checklist enforced | PR without completed Security Gate checklist fails CI | S | P0 |
| TC-SUP-05 | Quality gates | CI fails when `mypy --strict` (core), `tsc --strict`, linters, or coverage thresholds (≥ 90 % line / ≥ 80 % branch on `auth`, `vault`, `policy`, `mcp.validation`) are not met | S | P0 |
| TC-SUP-06 | Release findings | Release pipeline fails while any High/Critical finding is open without a valid waiver | S | P1 |

### 7.5 Platform

| ID | Title | Expected | Type | Pri |
| --- | --- | --- | --- | --- |
| TC-PLT-01 | Smoke E2E | Core scenarios pass on Windows, macOS, Linux | E | P0 |
| TC-PLT-02 | Packaging | Installable artifacts produced per OS; app starts; Core spawns | E | P1 |
| TC-PLT-03 | Keyring backend | Correct native backend selected on each OS; fallback when absent | I | P0 |

## 8. Performance verification

**Reference machine:** recorded in Week 1 in `docs/perf/REFERENCE_MACHINE.md` (CPU model, RAM, disk, OS, power profile). All reported numbers cite it.

**Method:** 20 warm-up runs discarded; ≥ 200 measured runs; report p50/p95/p99 and the raw CSV; run with the app idle otherwise; fixed Python/Node versions.

| ID | Requirement | Procedure | Pass |
| --- | --- | --- | --- |
| TC-PERF-01 | NFR-101 | Spawn `ref-stub` over STDIO → first successful `tools/list`; time from spawn call to result | p95 ≤ 150 ms |
| TC-PERF-02 | NFR-102 | Streamable HTTP to `ref-stub` with cached token/discovery; first successful `tools/list` | p95 ≤ 350 ms |
| TC-PERF-03 | NFR-103 | Microbenchmark of non-interactive policy decisions | p95 ≤ 20 ms |
| TC-PERF-04 | NFR-301 | Kill/restore connection; time to first successful request | p95 ≤ 2 s |

Third-party server start-up is excluded and reported separately for information.

## 9. Traceability matrix (requirement → tests)

| Requirement | Tests |
| --- | --- |
| FR-101, FR-112 | TC-AUTH-17, TC-UI-10 |
| FR-102 | TC-AUTH-01, 04, 10 |
| FR-103 | TC-AUTH-14 |
| FR-104 | TC-AUTH-02, 03 |
| FR-105 | TC-AUTH-15 |
| FR-106, FR-111, NFR-202 | TC-AUTH-06, 07 |
| FR-107 | TC-AUTH-05 |
| FR-108 | TC-AUTH-13 |
| FR-109 | TC-AUTH-09, 10 |
| FR-110 | TC-AUTH-16 |
| FR-201, FR-202 | TC-VAULT-01…04, TC-PLT-03 |
| FR-203 | TC-AUTH-11 |
| FR-204 | TC-VAULT-07 |
| FR-205, FR-207 | TC-VAULT-08, 09 |
| FR-206 | TC-VAULT-06 |
| NFR-201 | TC-VAULT-05 |
| FR-301 | TC-MCP-01, 02 |
| FR-302, FR-304 | TC-MCP-11, 13, 14 |
| FR-303, FR-306, FR-307 | TC-MCP-03…06 |
| FR-305, NFR-301 | TC-MCP-09, TC-PERF-04 |
| FR-308 | TC-MCP-12 |
| FR-309 | TC-AUTH-08 |
| FR-310 | TC-MCP-07, TC-A2A-07 |
| FR-501…FR-508 | TC-POL-01…12 |
| FR-401…FR-406 | TC-A2A-01…08 |
| FR-601, FR-602 | TC-BE-01, 05 |
| FR-603 | TC-BE-06 |
| FR-604 | TC-BE-02, 03 |
| FR-605 | TC-BE-10 |
| FR-606 | TC-BE-07 |
| FR-701…FR-706 | TC-UI-*, TC-POL-08 |
| NFR-101…103 | TC-PERF-01…03 |
| NFR-203 | TC-UI-01…05 |
| NFR-204, NFR-502, NFR-503 | TC-SUP-01…04 |
| NFR-205, NFR-501 | TC-SUP-05 |
| NFR-206 | TC-SUP-06 |
| NFR-303 | TC-UI-09 |
| NFR-402 | TC-UI-11 |
| NFR-302 | TC-PLT-01, 02 |
| NFR-401 | TC-UI-07 |

## 10. Exit criteria

| Milestone | Criteria |
| --- | --- |
| **MVP freeze (end Week 4)** | All P0 tests green on 3 OSes; no open High/Critical findings; NFR-101/102 measured and reported; demo script passes end to end |
| **Release (end Week 6)** | All P0 + P1 tests green; pentest findings fixed or documented waivers; every T-id has ≥ 1 passing test or a documented residual risk; SBOM + threat-model review signed off by the guide |
