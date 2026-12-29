---
name: developing
description: "Develops a feature end to end: plan, implement with tests, review to consensus. Use when taking work from idea to reviewed code."
---

# Developing

Three phases with exit gates: planning, implement, review. The plan is the contract.
Review divergence reopens planning; it never silently edits the plan.

For details, see:

* [planning.md](./references/planning.md): design tree, frontier questions, plan synthesis, depth and challenge pass
* [implementation.md](./references/implementation.md): the iterative loop, comment rules, quality objective
* [refactoring.md](./references/refactoring.md): the refactoring method and taste tests
* [performance.md](./references/performance.md): anti-pattern scan, severity, report format
* [review-loop.md](./references/review-loop.md): independent-session review loop and divergence handling

## When to Use

Use this skill when:

* Taking a feature, change, or fix from idea to reviewed code
* The user says "develop this", "build this feature", or "take this from plan to done"

Not for a single trivial edit, or a review-only request. Those skip the phases.

## Phase 1: Planning

Goal: shared understanding between agent and prompter.

1. Capture the seed: the feature, its scope, and its acceptance criteria. Fill readiness
   gaps or split the scope before building the tree.
2. Gather transitive context. Never ask the user for a fact you can discover.
3. Build the design tree and ask frontier questions one at a time
   ([planning.md](./references/planning.md)).
4. Synthesise the plan: approach, ordered steps, alternatives, risks, AC coverage.
5. Depth pass: the plan must be detailed enough to start coding. Scale depth to blast
   radius and run the challenge pass ([planning.md](./references/planning.md#depth)).
6. Confirm: *"Do we have a shared understanding?"* If no, return to step 2.
   Do not implement before the prompter confirms.

## Phase 2: Implement

Goal: the code matches the plan, and the codebase is easier to work with than before.
The phase is iterative: each iteration is one verifiable increment through a gate.

1. Baseline: run the smallest relevant build, test, and lint commands. Fix failures
   before editing.
2. Iterate ([implementation.md](./references/implementation.md)): edit one goal, gate,
   refactor, performance check, fit check, hygiene. Repeat until the gate is green,
   every planned step is done or its deviation explained, and no known refactor target
   remains.

Exit gate: the gate is green and the fit check passes.

## Phase 3: Review

Goal: consensus between implementer and reviewer.

1. Run the review loop: a fresh, independent session reviews the change against the
   plan ([review-loop.md](./references/review-loop.md)).
2. Fix the blocking findings inside the captured scope, rerun the gate, and run the
   next pass. Loop until consensus.
3. Consensus reached: offer the next step (commit, PR, or close) per the repo's flow.
4. Divergence: stop, diagnose why, and re-enter Phase 1. See the divergence rule below.

Iteration cap: three review passes without consensus, then escalate one focused
question to the prompter.

## The Divergence Rule

Divergence is a contract dispute, not a failure. The reviewer and the implementer
disagree about what "done" means. Handle it in order:

1. Stop implementing. Do not patch around the disagreement.
2. Diagnose: is the plan wrong, is the review wrong, or is the scope wrong?
3. Pull in the prompter with the divergent point as the seed.
4. Re-enter Phase 1 with that seed. The plan is renegotiated, not edited in place.

## Notes

* Run the [writing](../writing/SKILL.md) language pass on anything this skill writes
  for the prompter to read.
* Prefer the simplest implementation that holds up under review. Do not let perfection
  stall good code.