# Creating Skills with etemi-create-skill

This guide walks you through creating high-quality skills using the etemi-create-skill converter.

## The Skill Creation Workflow

```
Source Prompt → etemi-create-skill → Validated Skill Folder → Install → Use
```

## Step 1: Prepare Your Source Prompt

A good source prompt contains six elements:

| Element | Purpose | Example |
|---------|---------|---------|
| **Role** | Persona Claude adopts | "Act as a senior security engineer..." |
| **Context** | Background, domain knowledge | "Reviewing PRs for a Python/FastAPI codebase..." |
| **Commands** | Step-by-step instructions | "1. Check for SQL injection... 2. Verify auth..." |
| **Pitfalls** | Explicit prohibitions | "Never suggest fixes that break tests..." |
| **Format** | Exact output structure | "Output: JSON with `issues` array..." |
| **Closing** | Missing-input handling | "If no PR provided, ask for it" |

### Prompt Template

Copy this template and fill it in:

```
# Role
Act as a [persona] with expertise in [domain].

# Context
[Background: what system, what domain, who is the user, what's the goal]

# Task
[What the skill should accomplish, in imperative steps]

# Inputs
- Expected input: [file type, text, URL, etc.]
- Missing input behavior: [ask / use default / error]

# Constraints
- Must: [requirements]
- Must not: [prohibitions]
- Quality bar: [specific criteria]

# Output Format
[Exact structure: sections, fields, markup, file type]

# Examples (optional)
Input: [example]
Output: [example]

# Trigger Phrases
Use when the user: [list concrete triggers]
```

## Step 2: Run the Converter

```bash
# Option A: Inline prompt
/etemi-create-skill "Your filled template here"

# Option B: From file (recommended for complex prompts)
/etemi-create-skill @my-prompt-template.md
```

## Step 3: Review Generated Output

The converter produces:

1. **Analysis Summary** — Quick verification of understanding
2. **Folder Tree** — File structure preview
3. **File Contents** — Complete SKILL.md + supporting files
4. **Installation Commands** — Ready to copy-paste
5. **Suggested Enhancements** — Optional improvements

Review carefully! The converter preserves your constraints exactly.

## Step 4: Install and Test

```bash
# Install (user level)
cp -r generated-skill-name ~/.claude/skills/

# Test
/generated-skill-name "test input"
```

## Step 5: Iterate

If the skill doesn't behave as expected:
1. Update your source prompt
2. Re-run converter
3. Re-install (overwrites previous)
4. Test again

## Best Practices

### Writing Effective Descriptions

The description is the **only thing** Claude sees before loading your skill.

**Weak:**
> Helps with code reviews.

**Strong:**
> Performs a security-focused code review of Python/FastAPI pull requests, checking for OWASP Top 10 vulnerabilities, authentication bypasses, and input validation gaps. Outputs a structured JSON report with severity-ranked findings. Use when the user shares a PR diff, GitHub PR URL, or asks for a security review of Python backend code, even if they do not say "security".

### Naming Rules

- **Format:** kebab-case (`my-skill-name`)
- **Length:** ≤64 characters
- **Chars:** lowercase letters, digits, hyphens only
- **No:** spaces, underscores, uppercase, "claude", "anthropic"
- **Must match folder name exactly**

### Progressive Disclosure

Keep SKILL.md under 500 lines:
- **Level 1** (always): name + description
- **Level 2** (on trigger): SKILL.md body
- **Level 3** (on demand): `references/`, `assets/`, `scripts/`

Move to supporting files:
- Long examples → `assets/examples/`
- Detailed specs → `references/spec.md`
- Reusable templates → `assets/template.md`
- Mechanical operations → `scripts/helper.py`

### Validation Checklist

Before considering a skill done, verify:

- [ ] `python scripts/validate_skill.py path/to/skill` passes
- [ ] Description has trigger phrases ("Use when...")
- [ ] All constraints from source appear in Rules and Pitfalls
- [ ] No placeholders remain (TODO, TBD, [add details])
- [ ] All referenced files exist
- [ ] SKILL.md body ≤500 lines
- [ ] Missing-input behavior defined
- [ ] Quality Checklist at end of workflow

## Common Pitfalls

| Pitfall | Solution |
|---------|----------|
| Vague description | Add concrete triggers, file types, task types |
| Name mismatch | Ensure `name` in frontmatter = folder name |
| Placeholders left | Replace all TODO/TBD with actual content |
| Broken references | Run validator; fix missing files |
| Over 500 lines | Move detail to `references/` or `assets/` |
| First-person description | Rewrite in third person |

## Sharing Skills

### Via Git (Project Level)
```bash
git add .claude/skills/your-skill
git commit -m "feat: add your-skill for X"
git push
```

### Via Archive (Claude.ai)
The converter creates a `.skill` zip archive. Share this file directly.

### Via GitHub
Publish your skill as a repo for others to clone:
```
https://github.com/yourusername/your-skill-name
```

## Advanced: Adding Scripts

Only add scripts for **deterministic mechanical operations**:
- Validation
- Format conversion
- Scaffolding/boilerplate generation
- Data transformation

**Never** add scripts that:
- Need network access
- Require credentials
- Have unlisted dependencies
- Make subjective judgments

Script template:
```python
#!/usr/bin/env python3
"""Brief description. Stdlib only."""
import sys

def main():
    # Your logic
    return 0

if __name__ == "__main__":
    sys.exit(main())
```

## Resources

- [Skill Specification](references/skill-spec.md)
- [Template](assets/SKILL-template.md)
- [Validator](scripts/validate_skill.py)
- [Example Skills](examples/)