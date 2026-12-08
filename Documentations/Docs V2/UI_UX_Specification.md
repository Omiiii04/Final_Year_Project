# UI/UX Design Specification & Frontend Architecture — V2

**Project:** Unified Cross-Platform Client Framework for Secure MCP Access with Extensible A2A Interoperability
**Document version:** 2.0 (supersedes `Docs V1/UI_UX_Design_Specification_Frontend_System_Architecture.md`)
**Related:** [SRS §4.7](SRS.md) · [SDD §7](SDD.md) · [Security Gate](Security_Gate.md)

---

## 1. UX principles

| Principle | Meaning |
| --- | --- |
| **Zero-friction Guest mode** | Launch → Guest → local tool in ≤ 3 interactions (NFR-402); no account, no backend contact |
| **Protocol transparency** | Live, *redacted* view of MCP, OAuth/PKCE, audience checks and schema alerts |
| **Human-in-the-loop** | Exact-argument approvals for sensitive operations |
| **Security you can see** | Server health, issuer, scopes, expiry and schema status are always visible, never hidden in settings |
| **Honest failure** | Every error maps to a stable code plus a plain-language explanation and next step |
| **Desktop-first, responsive** | Electron layout scales to narrow windows; web/mobile thin clients (Phase 3) reuse components |

## 2. Frontend architecture

- **Electron renderer:** React + TypeScript (strict) + Tailwind CSS. Sandboxed, no Node, strict CSP, no remote content.
- **Preload bridge:** typed `window.api` generated from `packages/protocol`; every method is an allow-listed Core API call. No generic `invoke`.
- **State:** a small store fed by Core events (`server.state`, `approval.request`, `inspector.frame`, `agent.step`, `security.alert`). **Never holds secrets**; Core applies redaction before sending.
- **Visuals:** D3.js / Canvas for the delegation graph.
- **Rendering untrusted text:** tool descriptions, outputs and peer-agent text are rendered as **plain text** (escaped); no HTML/Markdown-with-links execution; links require confirmation.
- **Components are presentational** where possible so the Phase 3 web client can reuse them.

## 3. Workspace layout

```text
┌─────────────┬──────────────────────────────────────┬───────────────┐
│ Pane A      │ Pane B — Central workspace           │ Pane C        │
│ Navigation  │                                      │ Protocol      │
│ (260 px)    │  • Server detail & PRM configurator  │ Inspector     │
│             │  • Tool execution explorer           │ (320 px)      │
│ Identity    │  • Agent sandbox (LangGraph run)     │               │
│ MCP servers │  • A2A delegation graph (Phase 2)    │ JSON-RPC      │
│ A2A peers   │                                      │ OAuth/PKCE    │
│ Settings    │                                      │ Audience chk  │
│             │                                      │ Schema alerts │
└─────────────┴──────────────────────────────────────┴───────────────┘
```

| Pane | Contents |
| --- | --- |
| **A — Navigation** | Identity switcher (Guest/Enterprise), MCP server tree with health badges, A2A peer nodes (Phase 2), Settings |
| **B — Workspace** | **Server detail:** PRM (RFC 9728), AS metadata (RFC 8414), issuer, token expiry, granted scopes, negotiated protocol version, legacy-transport flag. **Tool explorer:** tools, parameter schemas, execution policy, schema hash and status. **Agent sandbox:** run output, steps, approvals. |
| **C — Inspector** | Live JSON-RPC frames, PKCE/OAuth step log, RFC 8707 audience checks, `iss` checks, schema-validation alerts — all redacted; filter and pause controls |

Narrow windows: Pane C becomes a drawer; Pane A collapses to icons.

## 4. Component catalogue

| ID | Component | Description | Interaction |
| --- | --- | --- | --- |
| COMP-UI-01 | Identity Switcher | Shows Profile (Guest/Enterprise) | Toggle; Enterprise opens OIDC sign-in in system browser |
| COMP-UI-02 | Server Health Badge | **Active · Expiring · Offline · Degraded · Suspect** (+ icon and text, never colour alone) | Click → server detail |
| COMP-UI-03 | Execution Policy Switch | Auto / Prompt / Deny per tool | Change policy (audited) |
| COMP-UI-04 | Telemetry Inspector | Redacted protocol log | Expand frames, filter, pause, copy |
| COMP-UI-05 | Human Approval Dialog | Modal confirmation | Approve / Deny (see §5) |
| COMP-UI-06 | A2A Delegation Graph | Agents and delegation edges with trust state | View Agent Card, trust indicators |
| COMP-UI-07 *(new)* | Schema Review Panel | Diff of old vs new tool definition when `SUSPECT_SCHEMA` | Approve new hash / keep blocked |
| COMP-UI-08 *(new)* | Issuer Confirmation | Shows the authorization server domain before first login | Continue / Cancel |
| COMP-UI-09 *(new)* | Vault Status & Unlock | Backend (OS keyring / fallback), lock state, passphrase warning | Unlock / lock |
| COMP-UI-10 *(new)* | Security Alert Toast/Center | `security.alert` events (iss mismatch, SSRF block, audit tamper) | Review details |

## 5. Key interaction flows

### 5.1 Guest → Enterprise

```mermaid
flowchart LR
    G["Guest (local only)"] --> S["Sign In"]
    S --> B["System browser: OIDC + PKCE"]
    B --> T["Token exchange (Core)"]
    T --> V["Stored in OS keychain / Vault"]
    V --> E["Enterprise: sync enabled (settings only)"]
```

1. Launch in Guest. 2. Choose **Sign In**. 3. Core generates PKCE and opens the system browser (never an embedded view). 4. Core completes the exchange and stores tokens. 5. UI updates; a banner states exactly what syncs ("server list and settings — never credentials").

### 5.2 Connect a protected server

Add URL → *Issuer Confirmation* (shows AS domain) → browser login → server `ACTIVE`, scopes and expiry displayed. On `SEC_ERR_PKCE_UNSUPPORTED`, `SEC_ERR_ISS_MISMATCH` or `SEC_ERR_SSRF_BLOCKED` the UI explains in plain language, offers no "continue anyway", and logs the event.

### 5.3 Human approval

The dialog is rendered by the Shell **only** from a Core `approval.request` event and shows:

- Server name and its verified issuer/transport badge
- Tool name and description (plain text) and current **schema hash status**
- **Exact arguments** (pretty-printed, secret-redacted, scrollable, never truncated silently)
- Why approval is needed (policy default, destructive annotation, new schema)
- Buttons: **Deny** (default focus) and **Approve once**

`Approve` → execute; `Deny` → agent receives `ERR_USER_DENIED`. Prompt flooding is rate-limited; repeated identical requests collapse into one with a counter. Optional "Always allow" is available only for tools the user changes via the policy switch, never from the dialog of a destructive tool.

### 5.4 Suspect schema

Tool flips to **Suspect** → Schema Review Panel shows a diff and heuristic signals → user chooses **Keep blocked** (default) or **Approve new definition** (records the approved hash).

## 6. States (required for every screen)

| State | Requirement |
| --- | --- |
| Empty | Explains what to do next (e.g. "Add your first MCP server") with one primary action |
| Loading | Skeleton or spinner with timeout message |
| Error | Stable code + plain explanation + next step; copyable details (redacted) |
| Offline | Clear banner; local STDIO tools remain usable; Enterprise sync paused |
| Degraded / Suspect | Badge + explanation + recovery action |
| Locked vault | Prompt to unlock; no partial data shown |

## 7. Design system

### 7.1 Colour tokens (corrected for WCAG 2.2 AA)

V1's tokens did not all meet its own "≥ 4.5:1" rule: measured contrast on white was Success `#00B894` **2.54:1** and Warning `#FDCB6E` **1.51:1**; on the dark surface `#1E1E2E`, Brand `#6C5CE7` and Danger `#D63031` were **3.38:1**. V2 keeps the V1 palette as *fill/accent* colours and adds text-safe variants.

| Purpose | Fill/accent (V1) | Text on **light** (`#FFFFFF`) | Text on **dark** (`#1E1E2E`) |
| --- | --- | --- | --- |
| Surface | Dark `#1E1E2E` / Light `#FFFFFF` | — | — |
| Brand | `#6C5CE7` (white text on it: 4.86:1 ✔) | `#6C5CE7` (4.86 ✔) | `#A29BFE` (6.76 ✔) |
| Success | `#00B894` | `#007A62` (5.30 ✔) | `#00B894` (6.47 ✔) |
| Warning | `#FDCB6E` | `#8A5A00` (5.93 ✔) | `#FDCB6E` (10.89 ✔) |
| Danger | `#D63031` (white text on it: 4.85:1 ✔) | `#D63031` (4.85 ✔) | `#FF7675` (6.33 ✔) |

(Ratios computed with the WCAG relative-luminance formula; re-verify in CI with a contrast check on the token file.) Status is never conveyed by colour alone: every badge has an icon and text.

### 7.2 Typography, spacing, motion

System UI font stack for the app shell; monospace for protocol frames. Base 14–16 px; 4-px spacing grid. Respect `prefers-reduced-motion`; no auto-playing animation.

### 7.3 Accessibility (WCAG 2.2 AA)

- Contrast ≥ 4.5:1 for text, ≥ 3:1 for UI components/graphics.
- Full keyboard navigation; visible focus ring; logical tab order; focus trapped in modals and returned on close.
- Dialogs: `role="dialog"`/`alertdialog`, labelled, default focus on the safe action (**Deny**).
- Live regions announce `security.alert`s politely/assertively by severity.
- Target size ≥ 24 × 24 CSS px; no keyboard traps; no information by colour alone.
- Verified by axe-core in CI plus a manual screen-reader pass before release (TC-UI-07).

### 7.4 Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl/Cmd + K` | Command palette |
| `Ctrl/Cmd + L` | Focus the protocol inspector |
| `Ctrl/Cmd + Shift + A` | Toggle Guest / Enterprise (confirms before switching) |
| `Esc` | Close dialog (= Deny in approval dialog) |

## 8. Security-driven UI rules

1. No secret ever appears in the UI; aliases and masked values only.
2. No "proceed anyway" for security rejections (PKCE, `iss`, audience, SSRF).
3. Untrusted text (tool descriptions, outputs, peer-agent text) is rendered inert.
4. Approval dialog content comes only from Core events and cannot be spoofed by tool output.
5. Opening external links requires explicit confirmation and shows the destination domain.

## 9. Phase 3 thin clients (documented)

Remote-only web (PWA) and mobile reuse the same components and Core API contract against a remote deployment; they hide STDIO features, never store long-lived tokens in browser storage, and show an explicit "remote-only" banner. A paired relay to desktop-local tools is out of scope until separately threat-modelled.
