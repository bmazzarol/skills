---
name: refactoring-code
description: "Must be invoked with \"refactor this\" or \"refactoring pass\"."
---

# Refactoring Code

Restructure existing code so it is easier to work on next time, without changing its
observable behaviour.

## When to Use

* The user says "refactor this" or "refactoring pass".
* The user asks to make a section of code easier to understand, maintain, or change
  without changing what it does.

## When NOT to Use

* Behaviour must change: that is feature work or a bug fix, not refactoring.
* Reviewing a diff that already exists: `reviewing-code`.
* Whole-system rewrites: `performing-technical-reviews`. Creating new projects or
  packages is in scope here when duplication across existing modules justifies it; a whole-system
  rewrite is discarding and rebuilding, which is not this skill.

## Process

### 1. Discover

Progressive discovery: read the target code, then grep out from it: callers, tests,
usages, config. Read everything if the project is small; the subsystem around the target
if medium; around the target if large. Know the behaviour of every line you will touch
before touching it.

Note the safety net while discovering: which tests cover the touched code, and do they
pass?

If the project depends on a shared in-house library (such as dotnet.common), search its
source for utilities that do what the touched code hand-rolls. Convention: the library
is checked out as a sibling of the project under the same work root: look there first
and search its source directly. If no local checkout exists, ask the user for one (or
clone the library repo). Only when neither is possible, fall back to `gh search code`
against the library repo on GitHub.

### 2. Gate

Check these before the first edit:

* The code is doomed or slated for deletion: stop and say so.
* No tests cover the touched code: add characterization tests that capture the current
  behaviour, and make them pass, before restructuring it. Stop if that safety net cannot
  be established.
* A section-level rewrite is clearly easier than patching: route to the section rewrite
  (step 4). A whole-system rewrite is out of scope; stop and say so.

Never refactor red: make existing tests pass before the first edit.

### 3. Design twice

Hold two structurally different options before the first edit (for example: patch in
place, rewrite the section, extract into a new shared project, or leave it). A new project or
package (for example a shared test project) is a valid option once duplication has reached the
third copy across module boundaries. Because it changes the build and dependency graph, present
it explicitly and create it only after the user approves. A library call can be one of the options, but
it is only chosen when the project already references the package or the reference was
introduced by an extraction approved in this pass, and the tests pin the behaviour of
both; otherwise it goes in the report as an adjacent finding. Score each
internally against behaviour preserved, workability (clarity, intent, good API design),
security, and performance. Pick the option that is best on all four; if one requires
trading one against another, surface that tradeoff to the user before proceeding.

### 4. Execute

One change, verify (build plus the project's test suite), next. Size each increment so
it stays verifiable and reversible.

* Single-goal edits; preserve signatures; lean on the compiler.
* Every increment must pass the taste tests below.
* An increment that fails verification: revert it and try a different approach.

#### Section rewrite

When small transformations cannot salvage a section: state in one line why and present
the replacement. Apply it only after the user gives go-ahead. It is one increment and
never creates new projects or moves public contracts; those are separate approved increments.

### 5. Report

* What changed, and the path chosen: why the alternatives lost.
* What was deliberately not changed.
* Adjacent findings (bugs, behaviour changes, missing tests): report them, never fix
  them silently.
* What was skipped or not checked, and any risk the user must know.

## Taste

Decision tests, applied to every increment:

* **Target**: easier for the next person to work on. A change that fails this is not
  a refactoring.
* **Length is not a yardstick.** Long but clear beats short but cryptic. A one-liner
  that needs decoding is not short.
* **Comments** stay only if they add context the code cannot show (the why, not the
  what) or fence code against being changed. Otherwise delete. Existing comments get the
  same test applied to their own words: compress to the shortest form that keeps every
  bit of context: terseness without losing context is fine. This applies to
  implementation comments only; API documentation, tool directives, and legal notices
  stay as-is: they can be externally visible. The urge to explain a block with a
  comment is an extract-and-name signal: extract the block and use the comment as the
  name.
* **Colocation trumps sharing.** Default: keep code next to its use. Tolerate the first
  duplicate, notice the second, extract at the third: the third reveals the real axis
  of variation; two copies are often similar by coincidence.
* **Exception**: extract early when the shared block has a simple interface (a deep
  module) that makes extension cheap without forcing reimplementation. The interface
  must be simpler than what it replaces; a shallow wrapper is a net negative: delete
  it.
* **Anti-tiny-extraction**: every extraction needs a name that removes the need to read
  the body. No such name, no extraction.
* **Abstractions cost.** Every abstraction must pay for itself; the simpler
  representation wins otherwise. Hiding essential complexity behind an abstraction
  backfires.
* **Design for deletion**: if this needed to go away tomorrow, how painful would it be?
  High pain means high coupling: that is the refactoring target.
* **Preservation**: moved or merged code keeps its error handling and validation. A
  shortcut with a known limit gets a `shortcut: <the limit>, <when to upgrade>`
  comment.
* **Order**: behaviour > no duplication > clarity > fewer elements. Clarity first,
  then optimize the measured bottleneck.
