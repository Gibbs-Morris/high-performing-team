---
applyTo: "docs/**"
---

- All Markdown files MUST pass markdownlint before commit. Run `npx markdownlint-cli2 "docs/**/*.md"` to validate. Use the markdownlint skill for commands, common violations, and auto-fix options.
- ADRs MUST follow docs/adr/ADR-TEMPLATE.md; update status and links when superseding.
- C4 artifacts live under docs/architecture/c4/<feature>/ with Mermaid diagrams named context.md, container.md, component.md.
- docs/work/<feature>/00-status.md MUST reflect current workflow state and test command outputs.
- Prefer links to canonical skills instead of duplicating long guidance.
