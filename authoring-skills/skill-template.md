# Skill Template

Fill in this template to create a new `SKILL.md`. Delete sections that do not apply.
Replace `{PLACEHOLDERS}` with actual values.

## Frontmatter

```yaml
---
name: {gerund-form-name}
description: {Auto-invokable: "Does X for Y." (≤ 150 chars, no trigger phrases) | User-invokable: "Must be invoked with \"phrase\" or \"phrase\"."}
---
```

**Naming rules:**

* Gerund form preferred: `analyzing-data`, `processing-forms`, `reviewing-prs`
* Lowercase letters, numbers, hyphens only — max 64 characters
* No XML tags, no reserved words (`anthropic`, `claude`)

**Description rules:**

* Third person only: "Processes Excel files…" not "I can process…" or "You can use this to…"
* **Max 150 characters.** Every extra character costs context in every session.
* **Auto-invokable skills** (agent decides when to invoke): one clause stating what the skill does, plus an optional "Use when..." clause for when it applies. The agent matches on the description alone.
  * Example: `description: "Creates a properly formatted change log for dotnet.common releases. Use when preparing releases."`
* **User-invokable skills** (only fire on explicit user request): start with `Must be invoked with` + 1–2 trigger phrases in quotes. No what-it-does explanation.
  * Example: `description: "Must be invoked with \"perform a major release\" or \"run the quarterly release\"."`
* No synonym lists, no implementation detail that belongs in the SKILL.md body.
* Be specific; avoid vague words like "helper", "utility", "tool"

## SKILL.md Body

````markdown
# {Skill Title}

{One or two sentences: what the skill does and why it exists. Only add context the model
doesn't already have.}

{If the skill has reference files, list them here as a table of contents:}

For details, see:
- [reference.md](./reference.md) — {what it contains}
- [template.md](./template.md) — {what it contains}

## When to Use

Use this skill when:

- {Specific scenario 1}
- {Specific scenario 2}
- {Trigger phrase the user would say}

## Process

{Choose the degree of freedom appropriate to the task:}

### High freedom (context-dependent, many valid approaches)

{Use numbered steps with natural language guidance. Trust the model to adapt.}

1. {Action — describe what to do, not how}
2. {Action}
3. {Action — include verification or confirmation}

### Medium freedom (preferred pattern, some variation acceptable)

{Numbered steps with key constraints called out.}

1. {Action}
2. {Action — note: always do X before Y}
3. {Verify: check that Z is true before proceeding}

### Low freedom (fragile operation, exact sequence required)

{Use specific commands or scripts. Leave little room for interpretation.}

1. Run the setup script:

   ```shell
   {exact command}
   ```

1. Validate the result:

   ```shell
   {validation command}
   ```

1. {Only proceed if output matches: `{expected output}`}

## {Optional: Additional Sections}

{Add sections as needed: Prerequisites, Error Handling, Notes, Examples.
Move any section >30 lines into a separate reference file.}

## Error Handling

If {step N} fails:

1. {Diagnostic check}
2. {Common fix}
3. If unresolvable, {report clearly and stop / suggest manual intervention}

````

## Progressive Disclosure Guidance

| Content size | Recommendation |
| --- | --- |
| SKILL.md <100 lines | Single file is fine |
| SKILL.md 100–500 lines | Consider splitting reference material into separate files |
| SKILL.md >500 lines | Must split — move domain details, examples, and large data out |
| Reference files >100 lines | Add a table of contents at the top of the file |

**Rules for reference files:**

* All referenced files are **one level deep** from SKILL.md — no nested chains
* Use descriptive filenames: `form-validation-rules.md`, not `doc2.md`
* Organize by domain when there are multiple: `reference/sales.md`, `reference/finance.md`

## Degree of Freedom Reference

| Degree | Use when | Format |
| --- | --- | --- |
| **High** | Multiple approaches valid; context drives choice | Natural language steps |
| **Medium** | Preferred pattern exists; some variation acceptable | Numbered steps with constraints |
| **Low** | Operation is fragile; consistency is critical | Exact commands and scripts |

## Common Sections to Include

| Section | Include when |
| --- | --- |
| **When to Use** | Always — drives auto-detection |
| **Prerequisites** | Setup or installation is needed |
| **Process** | Always — the core of the skill |
| **Error Handling** | Any step that can fail in a non-obvious way |
| **Notes / Caveats** | Non-obvious constraints or edge cases |
| **Examples** | Output quality depends on seeing examples |
