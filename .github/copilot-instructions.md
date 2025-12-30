# Repository Instructions

- Stack: C#/.NET; prefer xUnit for unit/integration tests and Playwright for E2E when justified. Use SOLID/DRY/KISS and junior-readable names.- Shell: use PowerShell (pwsh) for all scripts and commands; it runs cross-platform on Windows, Linux, and macOS.- Build/test commands (validate before changes): `dotnet --info`, `dotnet restore`, `dotnet build`, `dotnet test`. For Playwright projects, run the repo’s install script or `npx playwright install` before E2E tests.
- Workflow: work in vertical slices; always create a failing test commit first, then a passing commit. Keep diffs and commits small; avoid mixing refactors with new behavior without rationale.
- Documentation: when architecture changes, add/update ADRs in docs/adr and C4 diagrams under docs/architecture/c4/<feature>/ (context/container/component Mermaid). Keep docs/work/<feature>/00-status.md current through the state machine.
- Quality: tests must be deterministic and isolated; avoid hidden time/network dependencies. Prefer constructor/class fixtures for expensive setup. Use clear test names (`Method_ShouldDo_WhenCondition`).
- Markdown: all Markdown files MUST pass `npx markdownlint-cli2 "**/*.md"` before commit. Use the markdownlint skill for commands and common fixes.
- Boundaries: do not edit secrets, CI credentials, or vendor folders. Ask before adding dependencies or changing public contracts.
- PR size preference: small, reviewable slices; include commands run and results. If new artifacts were mandated, link them.
