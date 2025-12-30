# Agent Operating Guidance

- Purpose: run a vertical-slice, strict-TDD workflow with clear handoffs and owned artifacts per agent.
- State machine: Intake → Plan → TDD → Implement → Review → CI → Done (loop back on defects).
- Artifacts per slice live in docs/work/<feature>/00-status.md (HPT Beast Orchestrator), 01-plan.md (HPT Planner), 02-tests.md (HPT Test Author), 03-implementation-notes.md (HPT Implementer), 04-e2e.md (HPT E2E Test), 05-principal-review.md (HPT Principal Engineer), 06-ci-triage.md (HPT CI Triage).
- Documentation hygiene: ADR required for material architectural decisions; C4 diagrams under docs/architecture/c4/<feature>/ updated when boundaries change; use skills adr-writing and c4-diagrams.
- TDD enforcement: tests-first commit before code commit; principal engineer verifies ordering; test author logs commands and failure output in 02-tests.md.
- Tool use: prefer least privilege; orchestrator may invoke runSubagent. Respect boundaries: no secrets, no vendor/CI config edits without approval.
- Feedback loops: reviewers may hand back to implementer/test-author with `send: true` handoffs; CI triage loops failures to the right owner.
- Skills: repo-discovery, vertical-slicing, tdd-xunit-dotnet, playwright-dotnet-e2e, adr-writing, c4-diagrams, principal-review-checklist guide detailed steps; link instead of duplicating.
