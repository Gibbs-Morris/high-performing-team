---
name: vertical-slicing
description: Convert high-level requirements into small, end-to-end vertical slices with acceptance criteria and risks.
---

## When to use

- After intake to break a feature into independently releasable increments.

## Steps

1. Clarify goal, constraints, and guardrails (perf, security, UX).
2. Propose 2–4 slices, each delivering user-visible value.
3. For each slice, define:
   - Acceptance criteria (behavior + observability)
   - Test plan (unit first; E2E only when value flows through UI/APIs)
   - Likely touch-points (files/projects) and data boundaries
   - Risks and fallback
4. Sequence slices to maximize learning and reduce coupling.
5. Store in `docs/work/<feature>/01-plan.md`.

## Definition of Done per slice

- Failing test commit exists first.
- Passing commit follows with minimal code.
- Principal review cleared and ADR/C4 updated if architecture changed.

## Anti-patterns

- Slices that require multiple teams or long lead time.
- Overlapping acceptance criteria across slices.
- Bundling refactors with new behavior without justification.
