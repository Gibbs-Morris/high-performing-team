# AI Rules Changelog

## 2025-12-30

### Remove Duplicate Governance Docs

- Deleted 5 files from `docs/agentic-workflow/` that duplicated canonical sources:
  - `AGENT-MAP.md` (duplicated agent frontmatter in `.github/agents/*.agent.md`)
  - `ARCHITECTURE-POLICY.md` (duplicated `adr-writing` and `c4-diagrams` skills)
  - `TDD-POLICY.md` (duplicated `tdd-xunit-dotnet` skill + `tests.instructions.md`)
  - `SPEC-NOTES.md` (historical research notes, not governance)
  - `TOOL-INVENTORY.md` (incomplete placeholder notes)
- Kept: `README.md` (quick-start guide), `WORKFLOW-DIAGRAM.md` (visual diagrams)
- Rationale: single source of truth; policies belong in skills/instructions, not duplicated docs.

### Markdownlint Full Compliance

- Ran `npx markdownlint-cli2 "**/*.md"` and reduced 504 errors to 0.
- Created `.markdownlint.json` disabling rules: MD013 (line-length), MD033 (inline-html), MD041 (first-heading), MD060 (table-column-style).
- Fixed MD040 errors: added language specifiers (`markdown`, `text`) to fenced code blocks in adr-writing/SKILL.md, markdownlint/SKILL.md, WORKFLOW-DIAGRAM.md.
- Fixed MD029 error: corrected ordered list numbering in c4-diagrams/SKILL.md.
- Fixed MD032 errors: restructured nested lists in c4-diagrams/SKILL.md.
- Updated markdownlint skill table (MD060 formatting).
- All 34 Markdown files now pass linting.

### Markdownlint Rule and Skill

- Added rule: all Markdown files MUST pass `npx markdownlint-cli2` before commit.
- Created skill: `.github/skills/markdownlint/SKILL.md` with commands, common violations, auto-fix, and configuration guidance.
- Updated: `.github/copilot-instructions.md` (repo-wide rule), `.github/instructions/docs.instructions.md` (docs-specific rule with skill reference).

### PowerShell Cross-Platform Shell Standard

- Added rule: use PowerShell (pwsh) for all scripts and commands; runs on Windows, Linux, and macOS.
- Updated: `.github/skills/markdownlint/SKILL.md` to use `powershell` code blocks instead of `bash`.

### Markdownlint Pre-commit Hook

- Created: `.githooks/pre-commit` PowerShell script that validates staged Markdown files.
- Updated: markdownlint skill with hook installation instructions (`git config core.hooksPath .githooks`).

### Prompt Simplification and Tool Standardization

- Removed placeholder syntax from all handoff prompts (e.g., `[list paths]`, `[filter string]`).
- Prompts now direct agents WHERE to find context (artifact files, chat history) rather than expecting dynamic interpolation.
- Added `agent` and `todo` tools to ALL agents for consistent handoff and task-tracking capabilities.
- Updated WORKFLOW-DIAGRAM.md to reflect new prompt design philosophy.
- Files changed: all 8 agent files in .github/agents/; docs/agentic-workflow/WORKFLOW-DIAGRAM.md.

### Handoff Prompt Overhaul

- Rewrote all handoff prompts across 8 agents to use imperative COMMAND/CONTEXT/OUTPUT/REPORT structure.
- Added missing handoffs for feedback loops:
  - Planner/Architect/Test Author/Implementer/E2E → Orchestrator (report complete)
  - Implementer → Architect (architecture question)
  - Implementer → E2E Test (UI/API boundary)
  - Architect → Planner (need context)
  - Test Author → Planner (clarify requirements)
  - Test Author → Test Author (next slice)
  - E2E Test → E2E Test (reduce scope)
  - E2E Test → Implementer (code bug)
  - Principal → Architect (fix architecture)
  - Principal → E2E Test (request E2E)
  - CI Triage → CI Triage (re-run)
  - CI Triage → E2E Test (fix E2E failure)
  - Orchestrator → Orchestrator (escalate blocker)
- Updated WORKFLOW-DIAGRAM.md with expanded state machine, flowchart, handoff matrices per agent, and new sequence diagrams for feedback loops and multi-slice flows.
- Files changed: all 8 agent files in .github/agents/; docs/agentic-workflow/WORKFLOW-DIAGRAM.md.
- Conflicts resolved: none (additive changes).
- Refactors: prompts now follow consistent 4-part structure for clarity and machine-parseability.

### Previous Changes

- Added agent workflow governance (agents, skills, instructions, policies, templates) to enable vertical-slice TDD with ADR/C4 hygiene.
- Files: .github/copilot-instructions.md; .github/instructions/*.instructions.md; AGENTS.md; .github/agents/*.agent.md; .github/skills/*/SKILL.md; docs/agentic-workflow/*; docs/adr/ADR-TEMPLATE.md; docs/architecture/c4/README.md; docs/work/README.md; docs/ai/rules/CHANGELOG.md.
- Conflicts resolved: none (greenfield governance setup).
- Refactors: consolidated architecture/TDD guidance into dedicated policies; created skills for detailed procedures instead of duplicating text in global instructions.
- Updates: prefixed active agents with HPT naming and clarified handoff identifier mapping in HPT Test Author.
- Fixes: handoff targets now match HPT-prefixed agent names to ensure the correct agent runs.
- Change: C4 diagrams skill now mandates Mermaid code fences inside Markdown files (context.md/container.md/component.md) so GitHub renders diagrams.
- Review pass: aligned docs/architecture/c4/README.md, docs.instructions.md, workflow README, and AGENTS.md with HPT names and .md file conventions; removed stale mapping note from HPT Test Author.
