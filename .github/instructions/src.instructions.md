---
applyTo: "src/**,**/*.cs"
---

- Apply SOLID/DRY/KISS; choose junior-friendly names and clear seams for testing.
- Avoid public contract changes or new dependencies without approval and ADR if architectural.
- Prefer dependency injection over statics/singletons; keep side effects explicit.
- Keep methods small; surface errors with meaningful messages; log responsibly (no secrets).
- Ensure unit tests cover new behavior before merging; link to failing/passing commits in docs/work/<feature>/03-implementation-notes.md.
