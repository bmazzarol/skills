# Review Loop

The review is a process, not a tool. A **fresh, independent session** reviews the
change against the plan. The independence is the point: the reviewer derives findings
from artefacts alone, so every finding is reproducible and every disagreement is about
the contract, not about leaked context. Adapted from OpenCode review and
managing-dev-loops.

## Run a Pass

1. Start a **fresh agent session** with no implementation history. Do not reuse the
   implementer's session: shared context anchors the reviewer to the implementer's
   assumptions, and anchoring hides exactly the findings you need.
2. Hand it the artefacts:
   * The one-sentence scope note from implementation intake
   * The plan's key steps and acceptance criteria
   * The diff, or the changed files
   * The reviewer brief below
3. The reviewer returns findings, each labelled **blocking** or **non-blocking**, each
   tied to the plan, the acceptance criteria, or the code.

## Reviewer Brief

```text
You are reviewing a code change for correctness, readability, and maintainability.
Scope: {one-sentence scope note}
Plan: {key steps and acceptance criteria}
Files changed: {list}

1. Identify bugs, edge cases, or incorrect assumptions.
2. Flag deviations from the plan or project conventions.
3. Suggest simplifications that preserve behaviour.
4. Check tests: coverage of new behaviour, brittle assertions, over-mocking.
5. Label each finding blocking or non-blocking.

Do not comment on formatting or style issues that CI catches automatically.
```

Angle the brief to the change type:

| Change touches | Add to the brief |
|---|---|
| Public API surface | Naming, signatures, discoverability, backwards compatibility |
| Hot paths | Allocations, async anti-patterns, risk at expected scale |
| Concurrency | Shared state, lock scope, false sharing |
| Tests | Do they fail for the right reason if the implementation regresses? |

## Consensus

The loop has reached consensus when all of these are true:

* The baseline gate is green.
* The latest pass raises no blocking findings.
* The latest pass introduced no new blocking findings.
* Findings about scope or the plan itself are settled, not just patched around.

Non-blocking findings are recorded and offered to the prompter; they do not hold the
loop.

## The Loop

1. Run a pass: fresh session, artefacts in, findings out.
2. Classify findings. Fix the blocking ones inside the captured scope. Rerun the gate.
3. Run the next pass: fresh session again on the updated diff. A finding that recurs
   across passes is real; one that vanishes was likely anchored context. Increment the
   pass counter.
4. Consensus criteria met: stop and offer the next step.
5. Cap reached (three passes, blocking findings remain): escalate one focused question
   to the prompter.

## Divergence

Divergence means the reviewer and the implementer disagree about what "done" means.
Signals:

* A finding contradicts the plan or the accepted scope.
* The same blocking finding returns after two fix attempts.
* A fix for one finding breaks another finding.
* The reviewer requests work the plan never covered.

On divergence:

1. Stop implementing. Do not patch around the disagreement.
2. Diagnose which contract term is disputed: the plan, the review's standard, or the
   scope.
3. Pull in the prompter with the divergent point as the seed.
4. Re-enter the planning phase ([planning.md](./planning.md)) with that seed. The plan
   is renegotiated, not edited in place.

## Outcome Note

When the loop settles, write a short note: what was decided, what the reviewer
disagreed on, and any deferred trade-offs. It seeds the next divergence round if one
comes.