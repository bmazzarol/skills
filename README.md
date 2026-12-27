![skills](skills-icon.png)

# skills

**Agent skills that keep AI writing tight.**

A growing collection of skills for coding agents, following the
[Agent Skills specification](https://agentskills.io/specification). Drop them into
pi, Copilot, or anything else that reads `SKILL.md`, and your agent writes leaner.

## Why?

AI-written text bloats. Agent context bloats too, and bloated context makes
agents ignore the rules you care about. These skills compress the writing,
without losing the behaviour.

## Skills

| Skill | What it does |
|---|---|
| [writing](./writing/SKILL.md) | Cuts AI filler from agent context, docs, prose, and replies. One rule catalog, three audiences: it merges a token-economy checklist, an unslop pass, and a terse reply mode. |
| [authoring-skills](./authoring-skills/SKILL.md) | Creates and reviews skills: a fill-in template, a pass/fail checklist, and a test-and-iterate loop with a fresh session. |
| [developing](./developing/SKILL.md) | Develops a feature end to end: plan to shared understanding, implement through iterative increments, review to consensus via independent review sessions. Divergence renegotiates the plan. Refactoring and performance are internal methods, not separate skills. |

More skills land here as they prove themselves. Each one starts life in daily
work and gets tightened before it goes public.

## Cites

Skills reference each other by name. Rule numbers and section names are stable ids,
so a citation survives edits to the cited text.

| Skill | Cites |
|---|---|
| authoring-skills | writing: language pass on every skill file (checklist and testing guide) |
| writing | authoring-skills: structure questions, and the full test-and-iterate loop |
| developing | writing: language pass on everything the prompter reads. The review phase runs fresh independent sessions; no external review tool needed. Its implement phase rolls in refactoring and performance methods as internal references. |

## Setup

### Pi

```bash
git clone https://github.com/bmazzarol/skills.git ~/.pi-skills
mkdir -p ~/.pi/agent/skills
ln -s ~/.pi-skills/writing ~/.pi/agent/skills/writing
ln -s ~/.pi-skills/authoring-skills ~/.pi/agent/skills/authoring-skills
ln -s ~/.pi-skills/developing ~/.pi/agent/skills/developing
```

### GitHub Copilot

```bash
cd ~/.copilot
git clone https://github.com/bmazzarol/skills.git skills-repo
ln -s skills-repo/writing skills/writing
ln -s skills-repo/authoring-skills skills/authoring-skills
ln -s skills-repo/developing skills/developing
```

## Updating

```bash
cd ~/.pi-skills && git pull
```