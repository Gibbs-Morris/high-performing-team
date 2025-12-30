---
name: playwright-dotnet-e2e
description: Add stable Playwright-for-.NET E2E coverage only when a slice spans UI/API boundaries.
---

## When to use

- Behavior spans UI flow or contract where unit tests lack confidence.
- After unit coverage exists and passes.

## Steps

1. Confirm Playwright setup (`npx playwright install` or repo script) and base URL.
2. Select minimal, high-value scenarios (happy path + critical negative path).
3. Use resilient locators (role, aria-label, test ids); avoid brittle CSS.
4. Isolate state (fresh user/seed data) and avoid parallel flake unless safe.
5. Record scenarios and run commands in `docs/work/<feature>/04-e2e.md`.

## Commands

- `dotnet test <PlaywrightTestProject>.csproj` or `pwsh ./scripts/e2e.ps1`
- `npx playwright install` (only if repo lacks install hook)

## Anti-patterns

- Using E2E for simple logic already covered by unit tests.
- Relying on sleeps; prefer expect with timeouts.
- Sharing mutable global test state.
