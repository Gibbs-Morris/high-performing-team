---
name: principal-review-checklist
description: Principal Engineer rubric for SOLID/DRY/KISS, junior readability, and TDD commit order verification.
---

## When to use

- After implementation and tests are proposed for a slice.

## Checklist

- Architecture: boundaries respected; dependencies point inward; no hidden coupling.
- Code quality: SOLID/DRY/KISS applied; names clear for junior devs; no dead code.
- Tests: failing-first commit exists; passing commit follows; coverage meaningful; tests deterministic and isolated.
- Documentation: ADR/C4 updated if architecture changed; docs/work notes filled.
- Risk: migration steps, rollback, and observability in place if relevant.
- Commits: small, reviewable, ordered (tests then implementation); no unrelated changes.

## Anti-patterns

- Accepting changes without verifying test-first order.
- Allowing large, mixed commits that combine refactor + feature without rationale.
- Approving without checking ADR/C4 alignment.
