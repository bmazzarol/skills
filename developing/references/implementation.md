# Implementation

Iterative methods all the way down: every technique in this phase is a loop with a
gate, and each iteration produces one verifiable increment. Adapted from
managing-dev-loops, refactoring-code, and the .NET performance scan.

## Baseline

Before the first iteration, run the smallest relevant build, test, and lint commands
once. Fix failures before editing: a red baseline hides your regressions. Write a
one-sentence scope note at intake covering the change boundary and desired outcome,
and stay inside it.

## The Loop

Each iteration produces one verifiable increment:

1. **Edit.** One goal. Stay inside the scope note.
2. **Gate.** Rerun the baseline gate. Fix failures before anything else.
3. **Refactor.** Apply the taste tests to the touched code
   ([refactoring.md](./refactoring.md)). The gate stays green through every refactor
   step. A substantial refactor hands off to the full refactoring method
   ([refactoring.md](./refactoring.md#full-method-substantial-passes)).
4. **Performance check.** Did the iteration touch a hot path? Run the scan
   ([performance.md](./performance.md)) and fix the measured bottleneck.
5. **Fit check.** Compare the diff against the plan's key steps. Every planned step
   is done, or its deviation is recorded and explained to the prompter. A silent
   deviation is a broken contract.
6. **Hygiene.** Apply the comment rules below.

Repeat until: the gate is green, the fit check passes, and no known refactor target
remains.

## Iteration Cap

Three edit-gate-refactor cycles without a settled result: surface the state to the
prompter. Do not hand final editing responsibility to the reviewer; that is the review
phase.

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