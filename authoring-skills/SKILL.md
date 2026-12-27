---
name: authoring-skills
description: Creates and reviews skills following best practices. Use when building a new skill or tightening an existing one.
---

# Authoring Skills

A skill is a directory containing a `SKILL.md` plus optional supporting files, following
the [Agent Skills specification](https://agentskills.io/specification).

For details, see:

* [skill-template.md](./skill-template.md) — fill-in-the-blank SKILL.md template
* [skill-checklist.md](./skill-checklist.md) — pass/fail checklist before publishing
* [skill-testing-guide.md](./skill-testing-guide.md) — how to test and iterate a skill

## When to Use

Use this skill when:

* Creating a new skill from scratch
* Structuring or improving an existing skill

## Process

### Step 1: Understand the Intended Skill

Ask the user:

1. What should the skill do? (single sentence, active voice)
2. What user phrases should trigger it? (for user-invokable skills, these become the
   description; for auto-invokable skills, they inform the "what" clause)
3. Does it need supporting files? (templates, scripts, examples, reference data)
4. How fragile is the operation? (determines degree of freedom — see template)

### Step 2: Name the Skill

* **Gerund form**: `analyzing-data`, `processing-pdfs`, `authoring-skills`
* Lowercase letters, numbers, and hyphens only; max 64 characters
* Confirm the name with the user before creating any files

### Step 3: Draft the SKILL.md

Use [skill-template.md](./skill-template.md) as the starting point:

* Description **≤ 150 characters**, third person, one clause for what the skill does
* Description is unquoted YAML — wrap it in double quotes if it contains a colon followed
  by a space, quotes, or `#`
* SKILL.md body under 500 lines; move detail to separate reference files
* All file references are **one level deep** from SKILL.md
* Use forward slashes in all file paths

### Step 4: Create Supporting Files

Create only the files you need:

| File type | When to use |
|---|---|
| `*.md` reference | Detailed instructions, examples, domain knowledge |
| `*.md` template | Output scaffolds the user fills in |
| Scripts (`.sh`, `.py`) | Deterministic or fragile operations |

Place all files directly in the skill directory alongside `SKILL.md`.

### Step 5: Validate

1. Run the [writing](../writing/SKILL.md) language pass on every file.
2. Work through [skill-checklist.md](./skill-checklist.md). Fix any failed items before
   publishing.

### Step 6: Test

Follow [skill-testing-guide.md](./skill-testing-guide.md). At least one real usage
scenario must pass before the skill is committed.

### Step 7: Summary

Confirm:

1. Files created, each with its path
2. Checklist passed
3. Stage and commit the new skill files

## Notes

* Only add context the model doesn't already have
* Prefer a simpler skill that works reliably over a complex one that sometimes fails
* If a step fails, diagnose clearly and attempt to recover before reporting an error