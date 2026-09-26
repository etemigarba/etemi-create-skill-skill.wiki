# etemi-create-skill Wiki

Welcome to the etemi-create-skill wiki! This skill converts prompts, workflows, or instructions into installable Claude Code skills.

## Quick Links

- [Installation](installation.md)
- [Usage Examples](usage.md)
- [Creating Skills](creating-skills.md)
- [API Reference](api-reference.md)
- [Example Skills](examples/)

## Overview

etemi-create-skill is a meta-skill: it creates other skills. You give it a prompt you find yourself repeating, and it produces a complete, validated skill folder ready to install and share.

## Key Features

- **Prompt-to-Skill Conversion** — Turn any reusable prompt into a `/skill-name` command
- **Validation Built-In** — Runs comprehensive checks (naming, structure, placeholders, references)
- **Progressive Disclosure** — Three-level loading keeps context lean
- **Zero Dependencies** — Python stdlib only; runs anywhere
- **Claude.ai Compatible** — Packages as `.skill` archives for web upload

## Getting Started

1. Install the skill (see [Installation](installation.md))
2. Run `/etemi-create-skill "your prompt here"`
3. Follow the interactive workflow
4. Install the generated skill
5. Use your new `/custom-skill` command!

## Community

- [GitHub Discussions](https://github.com/etemigarba/etemi-create-skill/discussions)
- [Issue Tracker](https://github.com/etemigarba/etemi-create-skill/issues)
- [Related Skills](https://github.com/etemigarba?tab=repositories&q=skill)

## License

MIT License — Copyright (c) 2026 Prof. Etemi Joshua Garba