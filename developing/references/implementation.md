# Implementation

The inner dev loop: establish a baseline, iterate inside the captured scope, and leave
the code easier to work with. Adapted from managing-dev-loops.

## The Loop

1. **Intake.** Write a one-sentence scope note covering the change boundary and desired
   outcome. Stay inside it.
2. **Baseline gate.** Run the smallest relevant build, test, and lint commands before
   editing. Fix failures before proceeding. A red baseline hides your regressions.
3. **Edit.** Make the change yourself.
4. **Gate.** Rerun the baseline gate. Fix failures before anything else.
5. **Refactor.** Improve the shape of the code you just touched: naming, duplication,
   dead code, over-general abstractions. Keep the gate green through each refactor.
6. **Fit check.** Compare the diff against the plan's key steps. Every planned step is
   done, or its deviation is recorded and explained to the prompter. A silent deviation
   is a broken contract.
7. **Hygiene pass.** Run the comment and hygiene rules below.

## Comment Rules

A comment is a liability unless it has longevity and adds value the code itself cannot
convey.

* Comment only a *why* the code cannot show: invariants, external constraints,
  workarounds, security rationale.
* Never restate what the code does.
* Never reference transient context: ticket or PR numbers, dates, people, "fixed in",
  "as discussed".
* Never reference code that can move or be renamed; the comment will drift and lie.
* Explain a past bug as the constraint that prevents its recurrence.
* No TODO/FIXME/HACK in committed code; turn it into an issue.
* Update or delete stale comments when touching their code.
* In doubt, delete the comment.

## Quality Objective

* Prefer the simplest implementation that holds up under review.
* Each change should leave the code easier to work with.
* Allow pragmatic trade-offs that keep the loop moving. Do not let perfection stall
  good code.
* Raising a trade-off question to the prompter is always allowed. Feed the answer back
  into the loop.

## Refactoring and Performance

* **Refactoring:** step 5 above covers small refactors inline. For a substantial pass,
  run the [refactoring-code](../refactoring-code/SKILL.md) skill: discover, gate,
  design twice, execute in verifiable increments, report.
* **Performance:** on C#/.NET, run
  [analyzing-dotnet-performance-antipatterns](../analyzing-dotnet-performance-antipatterns/SKILL.md)
  for a tiered anti-pattern scan. On other stacks, measure before claiming a win and
  keep the measured delta with the change.

## Guardrails

* Do not hand final editing responsibility to the reviewer.
* Do not stop at the first acceptable pass if another gate run is still likely to
  change the code.
* Do not exceed three edit-gate-refactor cycles without surfacing the state to the
  prompter.