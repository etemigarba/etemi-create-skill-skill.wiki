# API Reference

## validate_skill.py

### Usage
```bash
python scripts/validate_skill.py <path-to-skill-folder>
```

### Exit Codes
| Code | Meaning |
|------|---------|
| 0 | Passed (warnings allowed) |
| 1 | Errors found |

### Output Format
```
WARNING: description may lack 'when to use' trigger wording.
ERROR: name 'MySkill' must be lowercase letters/digits separated by single hyphens.
FAILED: 1 error(s), 1 warning(s).
```
or
```
PASSED: 'my-skill' is valid (2 warning(s)).
```

### Validation Rules

#### Frontmatter
| Rule | Severity | Description |
|------|----------|-------------|
| Frontmatter exists | Error | Must open/close with `---` |
| `name` present | Error | Required field |
| `name` format | Error | kebab-case, ≤64 chars, no reserved words |
| `name` = folder | Error | Must match folder name exactly |
| `description` present | Error | Required field |
| `description` length | Error | ≤1024 characters |
| `description` no brackets | Error | No `<` or `>` |
| `description` trigger phrasing | Warning | Should contain "use when", "trigger", etc. |
| `description` third person | Warning | Not "I will", "I can" |
| Unknown frontmatter fields | Warning | Only known fields allowed |

#### Body
| Rule | Severity | Description |
|------|----------|-------------|
| Line count | Warning | ≤500 lines (move detail to references/) |
| Placeholders | Error | No TODO, TBD, [add details], lorem ipsum |
| Reference existence | Error | All `references/`, `assets/`, `scripts/` links must exist |

### Known Frontmatter Fields
```yaml
name: string          # Required
description: string   # Required
allowed-tools: string # Optional (Claude Code)
license: string       # Optional
metadata: object      # Optional
compatibility: object # Optional
```

### Regex Patterns

```python
NAME_RE = r"^[a-z0-9]+(-[a-z0-9]+)*$"
PLACEHOLDER_RE = r"\bTODO\b|\[add details\]|\bTBD\b|lorem ipsum"
RESERVED = ("claude", "anthropic")
```

## SKILL.md Frontmatter Schema

```yaml
---
name: string          # kebab-case, 1-64 chars, no reserved words
description: string   # 1-1024 chars, third person, trigger phrases
allowed-tools: string # Optional: comma-separated tool names
---
```

## Folder Structure Schema

```
<skill-name>/
├── SKILL.md              # Required
├── references/           # Optional
│   └── *.md              # Reference documents
├── scripts/              # Optional
│   └── *.py|*.sh|*.js    # Executable helpers
└── assets/               # Optional
    └── *                 # Templates, schemas, boilerplate
```

## Progressive Disclosure Levels

| Level | Files | Load Trigger |
|-------|-------|--------------|
| 1 | Frontmatter only | Skill discovery |
| 2 | SKILL.md body | Skill invocation |
| 3 | references/, assets/, scripts/ | Explicit reference in SKILL.md |

## Reference Link Format

In SKILL.md body, reference supporting files with backticks:
```markdown
- `references/spec.md` — read when designing the output format
- `assets/template.md` — use as output template
- `scripts/convert.py` — run after step 3 to generate output
```

The validator checks these links exist.

## Environment Variables

None required. The validator uses only stdlib.

## Integration

### GitHub Actions
```yaml
- run: python scripts/validate_skill.py .
```

### Pre-commit Hook
```yaml
- repo: local
  hooks:
    - id: validate-skill
      name: Validate Skill
      entry: python scripts/validate_skill.py .
      language: system
      types: [file]
```

### CI/CD Pipeline
```bash
# Validate all skills in a monorepo
for skill in skills/*/; do
  python scripts/validate_skill.py "$skill" || exit 1
done
```

## Error Messages Reference

| Error | Cause | Fix |
|-------|-------|-----|
| `SKILL.md not found` | Missing or wrong path | Check folder structure |
| `Malformed YAML frontmatter` | Missing `---` delimiters | Add opening/closing `---` |
| `name must be kebab-case` | Uppercase, spaces, underscores | Rename to `my-skill-name` |
| `name contains reserved word` | "claude" or "anthropic" in name | Choose different name |
| `name != folder name` | Frontmatter name ≠ folder | Make them identical |
| `description > 1024 chars` | Too long | Shorten description |
| `description has angle brackets` | `<` or `>` in description | Remove brackets |
| `Placeholder text found` | TODO/TBD/[add details] in files | Replace with real content |
| `SKILL.md links to X but not exist` | Broken reference | Create file or fix link |

## Version History

| Version | Changes |
|---------|---------|
| 1.0.0 | Initial release with full validation suite |