---
applyTo: "**/*Tests.cs,**/*Test.cs,**/*.Tests.csproj,tests/**"
---

- Follow strict TDD: add failing tests before implementation commits.
- Use xUnit patterns: Facts for single cases, Theories with data for variants; keep assertions focused and deterministic.
- Name tests `UnitUnderTest_ShouldOutcome_WhenCondition`; avoid over-mocking—prefer fakes at seams.
- Keep tests fast; isolate time and randomness with fakes and deterministic clocks.
- Do not remove or skip failing tests; fix underlying behavior or document rationale in docs/work/<feature>/02-tests.md.
