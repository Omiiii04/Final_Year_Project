# Threat Model — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Method:** trust-boundary data-flow analysis + STRIDE per component, plus protocol-specific attack classes (OAuth, MCP tool poisoning, agent prompt injection)
**Document version:** 2.0 (new in V2 — V1 had no threat model)
**Related:** [Architecture](Architecture.md) · [SRS](SRS.md) · [Security Gate](Security_Gate.md) · [Test Cases](Test_Cases.md)

> **How to keep this alive:** every feature PR states which threat IDs it touches (Security Gate checklist). New attack surface ⇒ new threat row in the same PR.

---

## 1. Scope & objectives

**In scope:** Electron Shell, Python Core, Vault, MCP connections (STDIO + Streamable HTTP), OAuth flows, Policy Engine/agent, optional backend (Enterprise), A2A (Phase 2), build/supply chain, and the coding-agent workflow used to build the project.

**Security objectives**

| ID | Objective |
| --- | --- |
| O1 | Credentials are never exposed in plaintext (disk, logs, UI, LLM context, backend). |
| O2 | A token is only usable for the server it was issued for. |
| O3 | Untrusted tool definitions, outputs and peer agents cannot cause unapproved actions. |
| O4 | The human approval decision is faithful: what is shown is what runs. |
| O5 | Guest mode contacts no backend; Enterprise sync never carries secrets. |
| O6 | Security-relevant events are recorded tamper-evidently. |

## 2. Assets

| ID | Asset | Why it matters |
| --- | --- | --- |
| A1 | Access/refresh tokens, API keys | Direct account/tool access |
| A2 | Vault key / passphrase | Unlocks all stored secrets |
| A3 | Tool schema integrity (registry + hashes) | Basis of tool trust |
| A4 | User data in tool inputs/outputs | Confidentiality |
| A5 | Audit log integrity | Accountability |
| A6 | Approval decisions | Authorization of sensitive actions |
| A7 | Host system (files, processes) | STDIO servers run locally |
| A8 | Source code & build pipeline | Supply chain |

## 3. Actors / adversaries

| ID | Actor | Capability |
| --- | --- | --- |
| X1 | Malicious or compromised MCP server | Serves poisoned tools/outputs, abuses discovery URLs |
| X2 | Malicious authorization server / phishing AS | Returns hostile metadata, mixes up issuers |
| X3 | Network attacker | Observe/modify unprotected traffic, DNS tricks |
| X4 | Local unprivileged malware | Reads files, talks to local sockets/ports, scrapes memory |
| X5 | Malicious peer agent (Phase 2) | Forged card, replayed tokens, hostile results |
| X6 | Prompt-injected LLM | Proposes harmful tool calls |
| X7 | Malicious dependency / package | Runs code in build or runtime |
| X8 | Curious/compromised backend operator | Reads synced data |
| X9 | Careless or manipulated coding agent | Leaks secrets, weakens controls, merges unreviewed code |

## 4. Trust boundaries

See [Architecture §4](Architecture.md): TB-1 device↔network, TB-2 renderer↔main, TB-3 main↔Core, TB-4 Core↔STDIO child, TB-5 Core↔LLM, TB-6 Core↔backend, TB-7 Core↔A2A peer.

## 5. Threat catalogue

STRIDE: **S**poofing · **T**ampering · **R**epudiation · **I**nformation disclosure · **D**enial of service · **E**levation of privilege.
Likelihood/Impact: **L**ow / **M**edium / **H**igh. Risk = qualitative combination after mitigation is *residual*.

### 5.1 OAuth & authorization

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | AS without PKCE S256 accepted (downgrade) | X2 | E | M | H | Reject if `S256` absent; legacy grants disabled | FR-104 | TC-AUTH-02 |
| T-02 | Authorization-code interception | X3/X4 | E | M | H | PKCE S256; loopback/`127.0.0.1` listener; single-use code | FR-102, FR-109 | TC-AUTH-01, TC-AUTH-10 |
| T-03 | AS mix-up (code sent to wrong AS) | X2 | S/E | M | H | Validate `iss` (RFC 9207) vs recorded issuer; issuer == metadata URL issuer | FR-105, FR-107 | TC-AUTH-05 |
| T-04 | Token audience confusion / cross-server reuse / passthrough | X1 | E | M | H | RFC 8707 `resource`; audience check; never forward tokens | FR-106, FR-111 | TC-AUTH-06, TC-AUTH-07 |
| T-05 | SSRF via malicious PRM / AS metadata / redirect | X1/X2 | I/E | H | H | HTTPS only; resolve-then-validate public IP; connect to validated IP; redirect/size caps | FR-309 | TC-AUTH-08 |
| T-06 | Loopback callback hijack / state fixation / CSRF | X4 | S | M | M | Ephemeral port, per-attempt `state`, single callback, short timeout | FR-109 | TC-AUTH-09 |
| T-07 | Phishing authorization server (malicious server names an attacker AS) | X1/X2 | S | M | H | Show issuer domain at first consent; user confirmation for new AS; no embedded webview | FR-102, FR-703 | TC-AUTH-12 |
| T-08 | Refresh-token theft/replay | X4 | I | M | H | Vault storage; rotate on use; revoke on failure; single-flight refresh | FR-201, FR-203 | TC-AUTH-11 |
| T-09 | Dynamic client registration abuse / rogue client | X1/X2 | S | M | M | Prefer CIMD; DCR flagged legacy; registration metadata validated | FR-108 | TC-AUTH-13 |

### 5.2 Credential storage

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-10 | Plaintext secrets on disk/logs/dumps | X4 | I | M | H | Keyring/encrypted vault only; redaction filter; post-suite disk secret scan | NFR-201 | TC-VAULT-05 |
| T-11 | Brute force of fallback vault | X4 | I | M | H | Argon2id with tuned cost; lockout/backoff on unlock | FR-202 | TC-VAULT-03 |
| T-12 | Memory scraping / swap / crash dump | X4 | I | M | M | Minimal secret lifetime; best-effort zeroization; no secrets in crash reports | FR-206 | TC-VAULT-06 |
| T-13 | Local malware reads OS keyring entries | X4 | I | M | H | OS access control; per-app entries; document residual risk | FR-201 | (residual) |
| T-14 | Row swap / ciphertext tampering in fallback vault | X4 | T | L | H | AES-256-GCM with AAD (kind\|owner\|alias); SQLCipher page HMAC | FR-202 | TC-VAULT-04 |

### 5.3 MCP transport & tool safety

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-15 | Tool poisoning (hidden instructions in descriptions/schemas) | X1 | T/E | H | H | Validation + injection heuristics; default `REQUIRE_CONFIRMATION`; `SUSPECT_SCHEMA` | FR-303, FR-502 | TC-MCP-03 |
| T-16 | Rug pull (schema/description changes after approval) | X1 | T | M | H | SHA-256 pinning; changed hash ⇒ `SUSPECT_SCHEMA` + re-approval | FR-306 | TC-MCP-05 |
| T-17 | Tool-name shadowing/collision | X1 | S | M | M | Namespace `server::tool`; collision flag | FR-307 | TC-MCP-06 |
| T-18 | STDIO command injection / path traversal / relative-path hijack | X4/X1 | E | M | H | Absolute path, no shell, reject metacharacters/`..`, scrubbed env | FR-301 | TC-MCP-01, TC-MCP-02 |
| T-19 | Indirect prompt injection via tool output | X1 | E | H | H | Untrusted tagging, size limit, injection scan, Policy Engine unaffected by content | FR-310 | TC-MCP-07, TC-POL-02 |
| T-20 | MITM / invalid certificate | X3 | I/T | L | H | TLS ≥ 1.2 verification, no verify-off switch in release builds; optional pinning (Enterprise) | INT-02 | TC-MCP-08 |
| T-21 | DoS: huge responses, slow server, reconnect storm | X1 | D | M | M | Size/time limits, backoff with jitter, bounded concurrency | FR-305 | TC-MCP-10 |
| T-22 | DNS rebinding / localhost server abuse | X1/X3 | E | M | H | Validated-IP connect; localhost requires explicit allow-list; Origin handling | FR-309 | TC-AUTH-08 |

### 5.4 Agent & Policy Engine

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-23 | Prompt injection leads to unauthorised tool call | X6 | E | H | H | All calls via Policy Engine; agent has no transport handle; policy independent of LLM text | FR-508 | TC-POL-01, TC-POL-02 |
| T-24 | Approval bypass: approve one call, execute another | X6 | T/E | M | H | Approval bound to request id + canonical argument hash; single use | FR-503 | TC-POL-04 |
| T-25 | Approval fatigue / spoofed dialog | X6 | S | M | M | Exact args shown; destructive defaults; prompt rate-limit; dialog rendered only by Shell from Core event | FR-503, FR-703 | TC-POL-08 |
| T-26 | Secret leakage into LLM context/logs | X6/X1 | I | M | H | Secret scanner/redaction before LLM and logs; aliases only | FR-504 | TC-POL-05 |
| T-27 | Runaway agent loop / cost exhaustion | X6 | D | M | M | max steps/calls, per-call timeout, loop detection | FR-507 | TC-POL-07 |
| T-28 | Server annotations used to lower policy | X1 | E | M | M | Annotations are hints; can only make policy stricter | FR-502 | TC-POL-03 |

### 5.5 Shell & IPC

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-29 | Renderer compromise (XSS) pivots to Core | X1/X6 | E | M | H | contextIsolation, sandbox, no Node, strict CSP, typed allow-listed IPC, no secrets in renderer, sanitise all rendered tool text | NFR-203 | TC-UI-01..03 |
| T-30 | Local process connects to Core socket | X4 | S/E | M | H | Owner-only socket/pipe ACL, per-launch token, peer-credential check, no TCP port | INT-07 | TC-UI-04 |
| T-31 | Malicious deep link / protocol handler | X3/X4 | E | L | M | Validate/allow-list scheme handlers; no auto-execution | NFR-203 | TC-UI-06 |

### 5.6 Backend (Enterprise)

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-34 | Broken access control / IDOR on sync endpoints | X3 | I/E | M | H | Per-user row isolation on every query; authorisation tests | FR-604 | TC-BE-03 |
| T-35 | JWT validation flaws (`alg:none`, wrong `aud`/`iss`, expired) | X3 | S | M | H | Strict algorithm allow-list; validate `iss`, `aud`, `exp`, signature | FR-604 | TC-BE-02 |
| T-36 | Secrets uploaded via sync/audit | X9/X4 | I | M | H | Schema forbids secret-shaped fields; server-side secret scan; client never sends them | FR-602 | TC-BE-05 |
| T-37 | Audit log tampering/deletion | X8/X4 | T/R | M | M | Hash chain; verification endpoint/CLI | FR-603, FR-606 | TC-BE-06 |
| T-38 | Guest mode leaks data to backend | X9 | I | M | H | Backend client disabled in Guest; network-capture test shows zero backend traffic | FR-601 | TC-BE-01 |

### 5.7 A2A (Phase 2)

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-39 | Forged or malformed Agent Card | X5 | S | M | M | Schema validation; signature verification when present; reject malformed | FR-401 | TC-A2A-02 |
| T-40 | Unverified agent abuses privileges | X5 | E | M | H | Read-only sandbox for unverified agents | FR-404 | TC-A2A-04 |
| T-41 | Attestation token replay/tamper | X5 | S/T | M | H | Short expiry, `aud`, `jti` replay cache, signature check | FR-403 | TC-A2A-05 |
| T-42 | Context leakage on delegation | X5 | I | M | H | Minimal-context bridge; unit tests assert absence of history/identity | FR-402 | TC-A2A-03 |
| T-43 | Hostile peer result (injection) | X5 | E | M | H | Treat as untrusted data; same scan/tag as tool output | FR-310 | TC-A2A-07 |
| T-44 | A2A/MCP credential reuse | X5 | E | L | H | Separate credentials per protocol | FR-405 | TC-A2A-06 |

### 5.8 Supply chain & development process

| ID | Threat | Actor | STRIDE | L | I | Mitigation | Req | Test |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-32 | Malicious/compromised dependency | X7 | T/E | M | H | Lockfiles, pinned versions, audit in CI, SBOM, minimal deps, new dep ⇒ ADR note, avoid very new releases | NFR-204 | TC-SUP-01 |
| T-33 | Coding agent leaks secrets, weakens controls, or merges unreviewed code | X9 | I/E | M | H | `AGENTS.md` rules, protected paths + CODEOWNERS, no merge rights, secret scanning, Security Gate | NFR-502/503 | TC-SUP-02, TC-SUP-03 |

## 6. Traceability (threat → requirement → test)

The threat tables above carry the mapping directly. The reverse view (requirement → tests) is in [Test_Cases.md §9](Test_Cases.md).

## 7. Residual risks (accepted, documented)

| ID | Residual risk | Why accepted | Compensating control |
| --- | --- | --- | --- |
| R1 | Local malware running as the same OS user can read the user's keyring entries (T-13) | OS-level design limit | Per-app entries; fallback vault with passphrase; documentation |
| R2 | Python cannot guarantee secret zeroisation (T-12) | Language/runtime limit | Short lifetimes, aliases, no secrets in dumps/logs |
| R3 | Injection heuristics are not complete (T-15, T-19) | Detection is probabilistic | Heuristics are only *signals*; the Policy Engine's decisions do not depend on them |
| R4 | A user can approve a harmful call (T-25) | Human decision is final | Exact-args dialog, destructive defaults, audit |
| R5 | Rapid spec changes (OAuth draft, MCP, A2A) | External | Spec pinning (Architecture §10), contract tests |

## 8. Review schedule

| When | Who | What |
| --- | --- | --- |
| Every feature PR | Author + reviewer | Update affected rows; tick Security Gate |
| End of Week 2 / 4 | Security lead role (P3) | Review T-01…T-31 |
| Week 6 | Whole team + guide | Final review, pentest results mapped to T-ids |
