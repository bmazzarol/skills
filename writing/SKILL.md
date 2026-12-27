---
name: writing
description: Cut AI filler from agent-facing context, docs, prose, and replies. Use when authoring skills, instructions, or prompts, or tightening text.
---

# Writing

One rule catalog, three audiences. Full rules: [language-rules.md](./language-rules.md).
Terse reply mode: [reply-mode.md](./references/reply-mode.md).

## When to Use

* Writing or editing a skill, instruction file, agent definition, or prompt
* Writing or editing docs, READMEs, commit and PR text
* Asked to tighten, compress, or optimise existing text
* Asked "is this efficient?" or "why is the agent ignoring this", where phrasing is the suspect

Skill structure (frontmatter, naming, file layout) belongs to
[authoring-skills](../authoring-skills/SKILL.md). This skill owns the language only.

## The Core Test

For every sentence, ask: **would the meaning or the behaviour change if this sentence were
removed or reworded?**

* No: cut it, or compress it to the shortest form that still says the same thing.
* Yes: keep it, in the shortest unambiguous form.

Never trade behaviour for tokens.

## Never Compress

Some text stays exact no matter how wasteful it looks:

* Code blocks, error strings, API and CLI names, file paths: verbatim
* Negation and quantifiers (`not`, `never`, `no`, `only`, `except`): dropping one flips meaning
* Numbers and units: exact
* Security warnings and irreversible-action confirmations: full, plain clarity
* Ordered step sequences: keep the order unambiguous
* Any phrasing where compression itself would create ambiguity: keep the plain form

## Audiences

Same catalog, different strictness:

| Audience | Examples | What changes |
|---|---|---|
| Agent-facing context | Skills, instructions, prompts | Strictest. Cut padding the model already knows. Measure words. Grammar stays normal. |
| Human-facing prose | Docs, READMEs, PR bodies | Cut AI tells (Cut 10, Typography). Articles and full sentences stay. |
| Agent replies | Chat responses | Reply mode: no preamble, no pleasantries, no narration between tool calls. |

## Process

### Mode: Author

1. Apply the rules in [language-rules.md](./language-rules.md) as you go.
2. Run the core test over the whole file.
3. Check the Never Compress list on every edit.

### Mode: Review

1. Identify the audience and its role. Always-on context (repo-wide and user instructions):
   be strictest there. On-demand files: be slightly looser.
2. Count the baseline with `wc -w -c`.
3. Scan against [language-rules.md](./language-rules.md), top to bottom.
4. Rewrite in place. If the rewrite is longer than the original, it is wrong.
5. Self-audit: re-read asking "what would change here?" Any difference that is not an intended
   fix is a regression. Restore it.
6. Report:

   ```markdown
   ## Context Review: {file or text}

   **Before:** {words} words, {chars} chars
   **After:** {words} words, {chars} chars ({pct}% smaller)

   Counts are a proxy for tokens, not exact token counts.

   ### Cuts
   - {what was removed} — {rule number and name, e.g. "Cut 1: filler"}
   ```

7. Offer a behaviour check: run one representative task in a fresh session and compare behaviour
   before and after. Run it whenever the context is always-on or drives fragile or irreversible
   steps. The full test-and-iterate loop lives in
   [authoring-skills' testing guide](../authoring-skills/skill-testing-guide.md).

## Error Handling

* If a rule and the core test conflict, the core test wins: keep whatever preserves behaviour.
* If the text cannot get shorter without changing behaviour, report it as already minimal and
  list why each remaining sentence is behaviour-critical.