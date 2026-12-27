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

More skills land here as they prove themselves. Each one starts life in daily
work and gets tightened before it goes public.

## Setup

### Pi

```bash
git clone https://github.com/bmazzarol/skills.git ~/.pi-skills
mkdir -p ~/.pi/agent/skills
ln -s ~/.pi-skills/writing ~/.pi/agent/skills/writing
```

### GitHub Copilot

```bash
cd ~/.copilot
git clone https://github.com/bmazzarol/skills.git skills-repo
ln -s skills-repo/writing skills/writing
```

## Updating

```bash
cd ~/.pi-skills && git pull
```