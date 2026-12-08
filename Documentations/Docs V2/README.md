# Docs V2 — Index

**Unified Cross-Platform Client Framework for Secure MCP Access with Extensible Agent-to-Agent (A2A) Interoperability**

Docs V2 supersedes [Docs V1](../Docs%20V1/) (kept as history). Start with the [V1 → V2 Changelog](V1_to_V2_Changelog.md) to see what changed and why.

## Product & requirements
| Doc | Purpose |
| --- | --- |
| [PRD](PRD.md) | Problem, goals, personas, journeys, KPIs, phases |
| [SRS](SRS.md) | Functional / non-functional / interface requirements (`FR-`, `NFR-`, `INT-`), error codes |

## Design
| Doc | Purpose |
| --- | --- |
| [Architecture](Architecture.md) | Tiers, trust boundaries, flows (Mermaid), deployment, spec baseline |
| [SDD](SDD.md) | Monorepo layout, Core API, module designs, schemas, error handling |
| [Runtime Agent Governance](Runtime_Agent_Governance.md) | Policy Engine, memory tiers, context budget |
| [UI/UX Specification](UI_UX_Specification.md) | Layout, components, approval dialog, states, accessibility, design tokens |
| [Architecture Decision Log](Architecture_Decision_Log.md) | Why each major decision was made (ADR-001…016) |

## Security & quality
| Doc | Purpose |
| --- | --- |
| [Threat Model](Threat_Model.md) | Assets, actors, 44 threats, residual risks |
| [Security Gate](Security_Gate.md) | Security rules, per-feature checklist, CI jobs, release gate |
| [Test Cases](Test_Cases.md) | Strategy, Security Lab fixtures, test cases, performance method, traceability |

## Delivery
| Doc | Purpose |
| --- | --- |
| [Implementation Plan](Implementation_Plan.md) | 6-week plan (4 MVP + 2 extension), task cards, demo script, cut list |
| [Team Roles](Team_Roles.md) | Roles (as in V1), RACI, interfaces |

## Related files outside this folder
- [`/AGENTS.md`](../../AGENTS.md) — rules for coding agents (Claude Code, Codex); [`/CLAUDE.md`](../../CLAUDE.md) points to it.
- [`/.github/pull_request_template.md`](../../.github/pull_request_template.md), [`/.github/workflows/security-gate.yml`](../../.github/workflows/security-gate.yml), [`/.github/CODEOWNERS`](../../.github/CODEOWNERS) — Security Gate scaffolding.

## Reading order for new contributors (and agents)
Changelog → PRD → SRS → Architecture → SDD → Threat Model → Security Gate → Implementation Plan → AGENTS.md.
