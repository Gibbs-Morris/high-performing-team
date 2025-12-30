---
name: c4-diagrams
description: Maintain lightweight C4 diagrams (context, container, component) for features under docs/architecture/c4/<feature>/, rendered via Mermaid code fences in Markdown for GitHub.
---

## When to use

- New feature, boundary change, or integration with external systems.
- When ADR documents a structural decision.

## Steps

1. Create/refresh `docs/architecture/c4/<feature>/README.md` with narrative and links.
2. Add/update Markdown diagram files with Mermaid fences so GitHub renders them:
   - `context.md` (level 1)
   - `container.md` (level 2)
   - `component.md` (level 3, optional)

   Each file MUST wrap the diagram in a fenced block: ```mermaid ...```.

3. Keep diagrams minimal: actors, systems, key containers, and primary flows.
4. Note assumptions and unresolved questions in README.

## Mermaid snippets

- Context starter (place inside ```mermaid fences in context.md):
graph TD
  User([User]) --> App[System]
  App --> External[(External Service)]

- Container starter (inside ```mermaid fences in container.md):
graph TD
  User([User]) --> API[Web/API]
  API --> Logic[Domain]
  Logic --> DB[(Data Store)]

## Anti-patterns

- Overly detailed diagrams that duplicate code.
- Stale diagrams not updated with ADR changes.
- Missing links between ADR and diagrams.
