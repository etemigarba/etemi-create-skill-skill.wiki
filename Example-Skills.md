# Example Skills

This directory contains example skills created with etemi-create-skill to demonstrate real-world usage.

## thesis-technical-review

**Purpose:** Structured pre-submission technical review of CS PhD/MPhil theses.

**Trigger:** User uploads thesis PDF, references dissertation chapter, or asks for examiner-style assessment.

**Files:**
- `SKILL.md` — Main skill definition
- `assets/report-template.md` — Output report template
- `references/review-criteria.md` — Detailed evaluation criteria
- `scripts/extract_pdf_text.py` — PDF text extraction (stdlib only)

**Usage:**
```bash
/thesis-technical-review @thesis.pdf
/thesis-technical-review "Chapter 4: Experimental Evaluation..."
```

---

## code-review-security

**Purpose:** Security-focused code review for Python/FastAPI, Node.js/Express, and Go services.

**Trigger:** User shares PR diff, GitHub PR URL, or asks for security review.

**Files:**
- `SKILL.md` — Main skill definition
- `assets/checklist.md` — OWASP Top 10 checklist
- `references/owasp-mapping.md` — CWE/OWASP mapping
- `scripts/parse_diff.py` — Git diff parser

**Usage:**
```bash
/code-review-security @pr-diff.patch
/code-review-security "https://github.com/org/repo/pull/123"
```

---

## api-design-review

**Purpose:** REST/OpenAPI design review with annotated spec output.

**Trigger:** User shares OpenAPI YAML/JSON, Postman collection, or asks for API review.

**Files:**
- `SKILL.md` — Main skill definition
- `assets/annotated-spec-template.yaml` — Output template
- `references/design-principles.md` — API design principles
- `scripts/validate_openapi.py` — OpenAPI validator

**Usage:**
```bash
/api-design-review @openapi.yaml
/api-design-review @postman-collection.json
```

---

## db-migration-review

**Purpose:** Database migration risk assessment with rollback verification.

**Trigger:** User shows migration file or asks about deployment safety.

**Files:**
- `SKILL.md` — Main skill definition
- `assets/risk-matrix.md` — Risk assessment matrix
- `references/migration-patterns.md` — Safe migration patterns
- `scripts/parse_sql.py` — SQL migration parser

**Usage:**
```bash
/db-migration-review @migrations/004_add_user_preferences.sql
```

---

## threat-model-stride

**Purpose:** STRIDE threat modeling with DREAD risk ratings.

**Trigger:** User describes system architecture or asks for threat modeling.

**Files:**
- `SKILL.md` — Main skill definition
- `assets/threat-model-template.md` — Output template
- `references/stride-guide.md` — STRIDE/DREAD reference
- `scripts/diagram_generator.py` — Mermaid diagram generator

**Usage:**
```bash
/threat-model-stride "E-commerce checkout with Stripe..."
/threat-model-stride @architecture.md
```

---

## Creating Your Own Examples

Want to contribute an example skill?

1. Create it with etemi-create-skill
2. Validate: `python scripts/validate_skill.py your-skill`
3. Test it works
4. Submit a PR with the skill folder under `docs/examples/your-skill/`

See [Creating Skills](creating-skills.md) for the full guide.