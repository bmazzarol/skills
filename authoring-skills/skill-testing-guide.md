# Skill Testing Guide

## Contents

* [The Model A/B Approach](#the-model-ab-approach)
* [Phase 1: Before Writing the Skill](#phase-1-before-writing-the-skill)
* [Phase 2: Creating and Refining with Model A](#phase-2-creating-and-refining-with-model-a)
* [Phase 3: Testing with Model B](#phase-3-testing-with-model-b)
* [Phase 4: Iterating Based on Observations](#phase-4-iterating-based-on-observations)
* [Gathering Feedback](#gathering-feedback)
* [Evaluation Template](#evaluation-template)

## The Model A/B Approach

Separate the roles:

* **Model A** — the expert who helps author and refine the skill (this session)
* **Model B** — a fresh agent session with the skill loaded, performing real tasks

Alternate improving the skill with Model A and testing with Model B until behavior is consistently
correct.

## Phase 1: Before Writing the Skill

Build evaluations first.

1. **Run without a skill**: Complete a representative task using only normal prompting. Note what
   you had to repeat, what it got wrong, and where you had to correct it.

2. **Identify the reusable pattern**: What information would future similar tasks need? Those are
   the gaps the skill must fill.

3. **Define three evaluation scenarios**: At least three concrete scenarios that represent real
   usage:

   ```markdown
   ## Evaluation Scenario 1
   Input: {user prompt that should trigger the skill}
   Expected behaviour: {what Model B should do}
   Pass criteria: {how to know it succeeded}

   ## Evaluation Scenario 2
   ...
   ```

4. **Establish a baseline**: Run the scenarios without a skill. Document where Model fails or
   needs extra prompting.

## Phase 2: Creating and Refining with Model A

1. Complete the task once manually, noting what worked.
2. Ask Model A to draft the skill from what was learned: _"Create a skill that captures this
   pattern. Include the rules about X and Y."_
3. Review for conciseness: _"Remove the explanation about {thing Model already knows}."_
4. Improve information architecture: _"Move the {large section} into a separate reference file."_
5. Validate against [skill-checklist.md](./skill-checklist.md).

## Phase 3: Testing with Model B

Start a **fresh agent session** with the new skill available.

### What to observe

Run each evaluation scenario and note:

| Observation | What it means |
| --- | --- |
| Skill activates on expected phrases | Description/triggers are correct |
| Skill does not activate when it should not | Scope is well-defined |
| Steps execute in the right order | Process structure is clear |
| Model reads reference files when needed | Progressive disclosure works |
| Model skips a critical step | Step needs stronger language (e.g., "MUST") |
| Model reads wrong file or wrong section | File names or references need clarification |
| Model gets confused mid-process | Terminology is inconsistent |
| Model invents steps not in the skill | Too much freedom; reduce degrees of freedom |

### Testing across models

Test with each model you plan to support:

| Model | Focus |
| --- | --- |
| **Fast model** | Does the skill provide enough guidance? |
| **Balanced model** | Is it clear and efficient? |
| **Powerful model** | Does it avoid over-explaining? |
| **Different model family** | Does it work outside the tuning family? |

If supporting multiple models, aim for instructions that work well with all of them.

## Phase 4: Iterating Based on Observations

When Model B struggles, return to Model A with specifics:

> _"When I asked Model B to {task}, it {wrong behaviour}. The skill says {relevant section}. Should
> we {proposed fix}?"_

**Common fixes:**

| Problem | Fix |
| --- | --- |
| Skips important step | Move it earlier; add "MUST" or "ALWAYS" |
| Misidentifies trigger | For auto-invokable: sharpen the "what" clause. For user-invokable: adjust the quoted trigger phrases. |
| Over-reads or ignores a file | Rename file more descriptively; adjust reference text |
| Produces wrong output format | Add a concrete example of correct output |
| Gets lost in a long process | Add a progress checklist to the process steps |
| Invents incorrect steps | Reduce freedom; add explicit constraints |
| Wordy prose or filler drift | Run the [writing](../writing/SKILL.md) language pass on the skill files |

Repeat: observe, diagnose, fix, re-test.

## Gathering Feedback

Once stable, share the skill with teammates:

* Does the skill activate when they expect it to?
* Are the instructions clear from their perspective?
* What scenarios does it handle well / poorly?

Incorporate the feedback.

## Evaluation Template

Copy this template for each evaluation scenario:

```markdown
## Evaluation: {scenario name}

**Trigger prompt:** {exact user input}

**Expected behaviour:**
- {behaviour 1}
- {behaviour 2}

**Pass criteria:**
- [ ] {observable outcome 1}
- [ ] {observable outcome 2}

**Actual behaviour (Model B):**
{notes from testing}

**Result:** PASS / FAIL

**Issues found:**
{notes for Model A}
```
