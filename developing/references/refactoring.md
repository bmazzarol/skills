# Refactoring

Restructure existing code so it is easier to work on next time, without changing its
observable behaviour. Adapted from refactoring-code.

## When

* Small refactor: apply the taste tests inline during the implementation loop.
* Substantial pass: run the full method below.
* Not refactoring when behaviour must change (that is feature work), or when the code
  is doomed (say so and stop).

## Full Method (substantial passes)

1. **Discover.** Progressive discovery: read the target code, then grep out from it:
   callers, tests, usages, config. Know the behaviour of every line you will touch
   before touching it. Note the safety net: which tests cover the touched code, and do
   they pass? Search the in-house shared library for utilities that do what the touched
   code hand-rolls.
2. **Gate.** Before the first edit:
   * Doomed or slated for deletion: stop and say so.
   * No tests cover the touched code: add characterization tests that capture the
     current behaviour, and make them pass, before restructuring.
   * A section-level rewrite is clearly easier than patching: route to a section
     rewrite, with the user's go-ahead.
   * Never refactor red: existing tests pass before the first edit.
3. **Design twice.** Hold two structurally different options before the first edit
   (patch in place, rewrite the section, extract into a shared project, or leave it).
   Score each against behaviour preserved, workability, security, and performance. Pick
   the option best on all four; surface a trade-off to the user before proceeding.
4. **Execute.** One change, verify (build plus the project's test suite), next.
   Single-goal edits; preserve signatures; lean on the compiler. Size each increment so
   it stays verifiable and reversible. An increment that fails verification: revert it
   and try a different approach.
5. **Report.** What changed, and why the alternatives lost. What was deliberately not
   changed. Adjacent findings (bugs, behaviour changes, missing tests): report them,
   never fix them silently. What was skipped, and any risk the user must know.

## Taste Tests (every increment)

* **Target:** easier for the next person to work on. A change that fails this is not a
  refactoring.
* **Length is not a yardstick.** Long but clear beats short but cryptic.
* **Comments** stay only if they add context the code cannot show. The urge to explain
  a block with a comment is an extract-and-name signal: extract the block, and use the
  comment as the name.
* **Colocation trumps sharing.** Tolerate the first duplicate, notice the second,
  extract at the third: the third copy reveals the real axis of variation. Exception:
  extract early when the shared block has a simple interface that makes extension cheap.
  A shallow wrapper is a net negative; delete it.
* **Anti-tiny-extraction:** every extraction needs a name that removes the need to read
  the body. No such name, no extraction.
* **Abstractions cost.** Every abstraction must pay for itself; the simpler
  representation wins otherwise.
* **Design for deletion:** if this needed to go away tomorrow, how painful would it be?
  High pain means high coupling; that is the refactoring target.
* **Preservation:** moved or merged code keeps its error handling and validation. A
  shortcut with a known limit gets a `shortcut: <the limit>, <when to upgrade>` comment.
* **Order:** behaviour > no duplication > clarity > fewer elements.