---
name: adr-writing
description: Capture architecture decisions with concise ADRs stored in docs/adr/ using the standard template.
---

## When to use

- Any meaningful architectural decision: new boundary, protocol, data contract, major dependency, or trade-off.

## Steps

1. Create `docs/adr/ADR-<NNNN>-<slug>.md` using the template below (NNNN = next sequence).
2. Fill Context, Decision, Consequences, Status (Proposed/Accepted/Superseded).
3. Link related ADRs and open questions.
4. Update C4 diagrams if structure or interactions change.

## Template

```markdown
# ADR-<NNNN> <Title>
- Status: Proposed | Accepted | Superseded by ADR-XXXX
- Date: <YYYY-MM-DD>
- Owners: <names/roles>

## Context
Brief facts and constraints.

## Decision
The choice and rationale.

## Consequences
Positive, negative, risks, follow-ups.

## Alternatives Considered
Option A (pros/cons), Option B, etc.
```

## Anti-patterns

- Writing ADRs after coding is done.
- Omitting consequences or migration steps.
- Duplicating ADRs instead of superseding with a link.
