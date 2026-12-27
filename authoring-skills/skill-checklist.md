# Skill Quality Checklist

Use this checklist before publishing or committing a skill. Every item must pass.

## Frontmatter

* [ ] `name` uses lowercase letters, numbers, and hyphens only
* [ ] `name` is in gerund form or action-oriented (e.g., `analyzing-data`, `create-skill`)
* [ ] `name` is max 64 characters
* [ ] `name` does not contain reserved words (`anthropic`, `claude`)
* [ ] `description` is non-empty and **≤ 150 characters**
* [ ] `description` is written in **third person** for auto-invokable skills ("Processes files…" not "I can process…"); user-invokable skills use the `Must be invoked with` form instead
* [ ] `description` does not contain XML tags
* [ ] Frontmatter is valid YAML — `description` is wrapped in double quotes if it contains a colon followed by a space, quotes, or `#`
* [ ] **Auto-invokable skills**: `description` states **what** the skill does in one clause. No trigger phrases — the agent decides from the description alone.
* [ ] **User-invokable skills**: `description` starts with `Must be invoked with` followed by **1–2 specific trigger phrases** in quotes. No what-it-does explanation.
* [ ] `description` does not repeat implementation detail already in the SKILL.md body
* [ ] `name` in frontmatter matches the directory name exactly

## SKILL.md Structure and Length

* [ ] SKILL.md body is under 500 lines
* [ ] Large detail sections (>30 lines) moved to separate reference files
* [ ] Reference files are **one level deep** from SKILL.md
* [ ] Includes a "When to Use" section
* [ ] Includes a "Process" section with numbered steps
* [ ] Steps have clear, actionable language

## Content Quality

* [ ] Only adds context the model doesn't already have
* [ ] Consistent terminology throughout (one term per concept)
* [ ] No time-sensitive information (no specific dates, version numbers that will go stale)
* [ ] No Windows-style paths (use forward slashes: `scripts/helper.py`, not `scripts\helper.py`)
* [ ] Examples are concrete, not abstract

## Degree of Freedom

* [ ] Degree of freedom (high/medium/low) is appropriate for the task's fragility
* [ ] High-freedom tasks use natural language; low-freedom tasks use exact commands/scripts

## Supporting Files

* [ ] All referenced files exist in the skill directory
* [ ] Filenames are descriptive (e.g., `form-validation-rules.md`, not `doc2.md`)
* [ ] Reference files longer than 100 lines have a table of contents at the top

## Scripts (if applicable)

* [ ] Scripts handle error conditions explicitly (no punting to the model)
* [ ] No magic constants (all values are justified and documented)
* [ ] Required packages are listed in instructions and verified as available
* [ ] Scripts are documented with clear purpose comments
* [ ] Validation/verification steps exist for critical or destructive operations
* [ ] Feedback loops (run, check, fix, repeat) are included where quality is critical

## Discovery

* [ ] Skill directory sits in the harness skills directory, or is symlinked there
* [ ] The harness discovers the skill (name and description load on startup)

## Testing (summary)

* [ ] At least one real usage scenario has been tested (see `skill-testing-guide.md`)
* [ ] Skill activates when expected (correct trigger phrases work)
* [ ] Skill produces correct output for at least one representative task

## Sign-off

All items checked: skill is ready to commit and use.
