# docs/work Workspace

Create a folder per feature slice: docs/work/<feature-slug>/.

Expected files per slice:

- 00-status.md: goal, constraints, TODO, state (Intake/Plan/TDD/Implement/Review/CI/Done), command log, open questions.
- 01-plan.md: vertical slices, acceptance criteria, test strategy, risks.
- 02-tests.md: failing tests authored, commands run, outcomes.
- 03-implementation-notes.md: implementation decisions, commands, debt.
- 04-e2e.md: E2E scenarios, locators, commands (only if warranted).
- 05-principal-review.md: checklist results and required changes.
- 06-ci-triage.md: CI failures summary, root cause, fix plan.

Follow state machine: Intake → Plan → TDD → Implement → Review → CI → Done. Update 00-status.md at each transition.
