---
name: tdd-xunit-dotnet
description: Enforce strict TDD with xUnit for .NET; write failing tests first, then minimal code to pass.
---

## When to use

- Every slice before implementation starts.

## Steps

1. Define expected behavior and edge cases.
2. Write failing unit/integration tests in xUnit (fast, deterministic).
3. Run tests; capture output in `docs/work/<feature>/02-tests.md`.
4. Only then implement minimal code to pass.
5. Refactor with tests green; keep coverage relevant.

## Test patterns

- Use `Fact` for single-case, `Theory` with inline/member data for variants.
- Prefer constructor/class fixtures for expensive setup; avoid hidden globals.
- Name tests `MethodOrBehavior_ShouldExpected_WhenCondition`.

## Commands

- `dotnet test -c Release` (or solution-specific configuration)
- Target project-specific test runs when needed: `dotnet test <project>.csproj --filter FullyQualifiedName~…`

## Anti-patterns

- Writing implementation before asserting failure.
- Broad integration tests when a unit seam exists.
- Flaky time/network-dependent tests; use fakes and deterministic clocks.
