# Installation Guide

## Prerequisites

- **Python 3.8+** — Required for the validation script
- **Git** — For cloning the repository
- **Claude Code** — Latest version for skill execution
- **Optional: Claude.ai account** — For web-based skill upload

## Installation Methods

### Method 1: User Level (Recommended for Personal Use)

Installs the skill globally for all your Claude Code projects.

```bash
# Clone to user skills directory
git clone https://github.com/etemigarba/etemi-create-skill-skill.git ~/.claude/skills/etemi-create-skill

# Verify installation
ls ~/.claude/skills/etemi-create-skill/
```

**Restart Claude Code** to discover the new skill.

### Method 2: Project Level (Recommended for Teams)

Installs the skill in a specific project. Shareable via git.

```bash
# From your project root
git clone https://github.com/etemigarba/etemi-create-skill-skill.git .claude/skills/etemi-create-skill

# Commit to share with team
git add .claude/skills/etemi-create-skill
git commit -m "feat: add etemi-create-skill for prompt-to-skill conversion"
```

**Restart Claude Code** in that project.

### Method 3: Claude.ai Web Upload

For use in the Claude.ai web interface.

1. Download the latest `.skill` archive from [Releases](https://github.com/etemigarba/etemi-create-skill-skill/releases)
2. In Claude.ai: **Settings → Capabilities → Skills**
3. Click **Upload** and select the `.skill` file
4. The skill is now available in your Claude.ai sessions

## Verification

After installation, verify the skill works:

```bash
# Run the validator on itself
python ~/.claude/skills/etemi-create-skill/scripts/validate_skill.py ~/.claude/skills/etemi-create-skill

# Should output: PASSED: 'etemi-create-skill' is valid (X warning(s)).
```

## Troubleshooting

### Skill Not Appearing
- Restart Claude Code completely (not just new session)
- Check the path: `~/.claude/skills/etemi-create-skill/SKILL.md` must exist
- Run validator to check for errors

### Permission Errors (Windows)
```powershell
# Run PowerShell as Administrator
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

### Python Not Found
- Install Python from [python.org](https://python.org) or use `winget install Python.Python.3.11`
- Ensure `python` is in PATH

## Uninstallation

```bash
# User level
rm -rf ~/.claude/skills/etemi-create-skill

# Project level
rm -rf .claude/skills/etemi-create-skill
```

## Next Steps

- [Usage Examples](Usage.md)
- [Creating Your First Skill](Creating-Skills.md)