# Review Loop

Open Code Review (`ocr`) reviews the change. The loop runs until **consensus** or
**divergence**. Adapted from managing-dev-loops and thoroughly-reviewing-code.

## Trigger

Run `ocr` on the current change (installed via the nix config). Pass the scope note
from the implementation phase as context: the change boundary, the desired outcome,
and the plan's acceptance criteria.

## Consensus

The loop has reached consensus when all of these are true:

* The baseline gate is green.
* `ocr` raises no blocking (must-fix) findings.
* The latest pass introduced no new blocking findings.
* Findings about scope or the plan itself are settled, not just patched around.

Non-blocking findings are recorded and offered to the prompter; they do not hold the
loop.

## The Loop

1. Run `ocr`.
2. Classify findings: blocking or non-blocking.
3. Fix the blocking findings inside the captured scope. Rerun the gate.
4. Rerun `ocr`. Increment the pass counter.
5. Consensus criteria met: stop and offer the next step.
6. Cap reached (three passes, blocking findings remain): escalate one focused question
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