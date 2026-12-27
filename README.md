# skills

My public agent skills. Mined from daily work, tightened for portability.

## Skills

| Skill | Purpose |
|---|---|
| [writing](./writing/SKILL.md) | Tighten any writing: agent-facing context, docs, prose, and replies. Merges writing-for-agents, unslop, and caveman into one rule catalog with three audiences. |

## Setup

Each skill is a directory with a `SKILL.md`, following the
[Agent Skills specification](https://agentskills.io/specification).

### Pi

```bash
git clone https://github.com/bmazzarol/skills.git ~/.pi-skills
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