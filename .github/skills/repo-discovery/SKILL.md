---
name: repo-discovery
description: Discover solution layout, .NET build/test commands, and existing conventions before planning a slice.
---

## When to use

- At workflow start for any new feature or bug slice.
- After major refactors or dependency upgrades.

## Steps

1. List repository roots and solution files (`*.sln`, `*.csproj`).
2. Identify test projects (xUnit) and Playwright setup.
3. Capture build/test commands (`dotnet build`, `dotnet test`, Playwright install/run) and prerequisites (`dotnet --info`).
4. Note coding conventions (namespaces, folder layout, DI patterns) from existing code/tests.
5. Record findings in the active slice plan (`docs/work/<feature>/01-plan.md`).

## Commands

- `dotnet --info`
- `dotnet restore`
- `dotnet build`
- `dotnet test -c Release` (or matching configuration)
- `pwsh ./playwright.ps1 install` or `npx playwright install` if present

## Examples

- Map `src/` vs `tests/` vs `e2e/` folders and key entrypoints (Program.cs, Startup).
- Document standard test base classes or fixtures.

## Anti-patterns

- Skipping restore/build command validation.
- Assuming default test projects without checking csproj references.
- Ignoring Playwright install requirements before running E2E tests.
