# Agentic Workflow Guide

## Quick start (VS Code)

1. Open workspace and ensure .github/agents are loaded.
2. In chat, select **HPT Beast Orchestrator** (or run via @HPT Beast Orchestrator).
3. Provide the high-level requirement; orchestrator creates docs/work/<feature-slug>/ and 00-status.md.
4. Use the handoff buttons (auto-send) to HPT Planner → HPT Architect → HPT Test Author → HPT Implementer → HPT E2E Test (if needed) → HPT Principal Engineer → HPT CI Triage → Done.
5. Allow orchestrator to invoke subagents with `runSubagent` for repo discovery or planning tasks in parallel.

## Quick start (Rider)

1. Open Copilot Chat, choose **HPT Beast Orchestrator** in the agent dropdown.
2. Start with the requirement; ensure the orchestrator updates docs/work/<feature-slug>/ files.
3. Use handoff prompts/buttons to step through the same state machine. Rider tool picker must be configured to enable required tools.

## State machine

- Intake → Plan → TDD → Implement → Review → CI → Done. Update docs/work/<feature>/00-status.md at every transition with state, TODOs, and command results.

## Creating a feature workspace

1. Derive <feature-slug> from the requirement (kebab-case).
2. Create docs/work/<feature-slug>/ with files 00–06 (see docs/work/README.md).
3. Log goal, constraints, and open questions in 00-status.md before planning.

## Subagents

- Orchestrator can call subagents via `runSubagent` for repo discovery and slice planning while others are busy.
- Keep `infer: true` on agents intended for subagent use.

## Handoffs

- All handoffs have `send: true` to auto-advance with prefilled prompts. Review contexts before accepting.

## Command expectations

- Validate `dotnet --info`, `dotnet restore`, `dotnet build`, `dotnet test`; run Playwright install/tests when E2E present.
- Record command outputs in 00-status.md and relevant step files.

## Documentation requirements

- ADR for meaningful architectural decisions; use docs/adr/ADR-TEMPLATE.md.
- C4 diagrams under docs/architecture/c4/<feature>/ when boundaries or flows change.
- Prefer referencing skills instead of duplicating long procedures.
