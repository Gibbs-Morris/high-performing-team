---
name: markdownlint
description: Run markdownlint CLI to validate Markdown files and fix violations.
---

# Markdownlint Skill

Validate and fix Markdown files using the markdownlint CLI.

## Prerequisites

Ensure markdownlint-cli2 is available via npx (no install required):

```powershell
npx markdownlint-cli2 "**/*.md"
```

Or install globally:

```powershell
npm install -g markdownlint-cli2
```

## Commands

### Lint all Markdown files

```powershell
npx markdownlint-cli2 "**/*.md"
```

### Lint specific file or folder

```powershell
npx markdownlint-cli2 "docs/**/*.md"
npx markdownlint-cli2 "README.md"
```

### Auto-fix violations

```powershell
npx markdownlint-cli2 --fix "**/*.md"
```

### Lint with config file

If `.markdownlint.json` or `.markdownlint.yaml` exists in the repo root, it will be used automatically.

```powershell
npx markdownlint-cli2 --config .markdownlint.json "**/*.md"
```

## Common Violations

| Rule  | Description                                          | Fix                                        |
| ----- | ---------------------------------------------------- | ------------------------------------------ |
| MD001 | Heading levels should increment by one               | Don't skip heading levels (h1→h3)          |
| MD009 | Trailing spaces                                      | Remove spaces at end of lines              |
| MD010 | Hard tabs                                            | Use spaces instead of tabs                 |
| MD012 | Multiple consecutive blank lines                     | Use single blank lines                     |
| MD022 | Headings should be surrounded by blank lines         | Add blank line before/after headings       |
| MD031 | Fenced code blocks should be surrounded by blank lines | Add blank line before/after code blocks  |
| MD032 | Lists should be surrounded by blank lines            | Add blank line before/after lists          |
| MD034 | Bare URLs                                            | Wrap URLs in angle brackets or use link syntax |
| MD041 | First line should be a top-level heading             | Start file with `# Title`                  |
| MD047 | Files should end with a single newline               | Add newline at end of file                 |

## Workflow Integration

### Pre-commit Hook (Recommended)

The repo includes a pre-commit hook at `.githooks/pre-commit` that automatically runs markdownlint on staged Markdown files.

**Enable the hook (one-time setup):**

```powershell
git config core.hooksPath .githooks
```

The hook will:

1. Detect staged `.md` files
2. Run markdownlint on only those files
3. Block the commit if violations exist
4. Suggest the auto-fix command

### Manual Workflow

1. **Before committing**: Run `npx markdownlint-cli2 "**/*.md"` to check for violations.
2. **Auto-fix first**: Run with `--fix` to resolve simple issues automatically.
3. **Manual fixes**: Address remaining violations by hand.
4. **Verify clean**: Re-run lint to confirm all issues resolved.

## Configuration

Create `.markdownlint.json` in repo root to customize rules:

```json
{
  "default": true,
  "MD013": false,
  "MD033": false,
  "MD041": false
}
```

Common rules to disable:

- `MD013`: Line length (often too restrictive for docs)
- `MD033`: Inline HTML (needed for some Markdown features)
- `MD041`: First line heading (not always applicable)

## Ignore Patterns

Create `.markdownlintignore` in repo root:

```text
node_modules/
vendor/
**/CHANGELOG.md
```
