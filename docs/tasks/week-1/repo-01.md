# repo-01 — Create the repository scaffold

Week 1 · Foundations · Owner role P1

Create the directory map in §2 of [AGENTS.md](../../../AGENTS.md). This is the monorepo scaffold assigned to P1 in the [implementation plan](<../../../Documentations/Docs V2/Implementation_Plan.md>). Runtime requirements, threat IDs and security test cases do not apply to a directory-only change.

## Files in scope

- `docs/tasks/week-1/repo-01.md`
- `apps/desktop/.gitkeep`
- `services/core/.gitkeep`
- `services/backend/.gitkeep`
- `packages/protocol/.gitkeep` (protected path, owner review required)
- `tests/fixtures/security-lab/.gitkeep`
- `infra/compose/.gitkeep`
- `infra/terraform/.gitkeep`
- `docs/specs/.gitkeep`
- `docs/security/.gitkeep`
- `docs/perf/.gitkeep`

## Acceptance checks

- Check each path in §2 before creating the scaffold and record which directories are missing.
- Repeat the check after creating the directories. Every mapped directory must exist, including both existing documentation versions.
- Verify Git includes every new leaf directory and each placeholder is empty.

## Security Gate

The change adds only this task card and empty placeholders. Application code, dependencies, schemas, fixture implementations and spec snapshots are outside this card. The protocol directory requires its owner's review before merge.
