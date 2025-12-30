# C4 Diagram Workspace

- Each feature gets its own folder: docs/architecture/c4/<feature-slug>/.
- Required files: README.md (narrative and links), context.md, container.md; component.md optional.
- Use Mermaid code fences (```mermaid ...```) in Markdown files for GitHub rendering; keep elements minimal (actors, systems, containers, key flows).
- Align diagrams with ADRs; link to relevant ADR IDs and docs/work/<feature>/00-status.md.
- Update diagrams when boundaries, integrations, or data flows change.
