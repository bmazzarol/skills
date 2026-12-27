# Planning

Model the plan as a **design tree**: every decision branches into the decisions that
depend on it. Work the tree in rounds: gather all discoverable context first, then ask
only the **frontier**: decisions whose prerequisites are already settled.

Adapted from developing-plans and performing-technical-reviews.

## Process

### 1. Capture the seed

Get the user's feature, plan, or idea. If it is not stated clearly, ask one clarifying
question to root the design tree.

Check the seed for readiness gaps before building the tree:

| Signal | Gap |
|---|---|
| No acceptance criteria | Cannot verify coverage in the plan |
| Open questions in the body (TBD, unanswered mentions) | Decisions needed before planning |
| Referenced artefacts not linked ("see the design") | External dependency blocks planning |
| Scope spans unrelated bounded contexts | Candidate for split |

Fill the gaps interactively, or split the scope, before step 2.

### 2. Gather transitive context

Before asking any decision question, find everything discoverable the answers might
depend on:

* Read referenced files, docs, and code paths.
* Search the repository for related implementations, patterns, or prior art.
* Fetch referenced issues or PRs.
* Dispatch sub-agents to explore large or uncertain areas in parallel.
* Record every discovered fact in the conversation.

Do not ask the user for a fact that can be discovered. If a question's answer depends
on a still-running exploration, leave it out of the current frontier.

### 3. Build the design tree

From the seed and discovered context, identify the decisions the user must make. Model
them as a tree where each node is a decision and edges are prerequisite relationships.

A decision belongs in the tree if answering it would change the plan, reveal an
assumption, or unblock later questions.

### 4. Compute the frontier

The frontier is every decision whose prerequisites are settled: answered by the user,
implied by discovered context, or given in the seed. Ask only frontier questions this
round. A question that depends on another open question belongs to a later round.

### 5. Ask frontier questions one at a time

For each frontier question:

1. Ask it directly, with a concise title and body.
2. Offer a recommended answer as the first option, marked `(Recommended)`.
3. Always include an explicit **"Leave open"** option.
4. Capture the answer and mark the decision as settled.

If the frontier is empty, go to step 7.

### 6. Update the tree and repeat

Answers settle decisions and may expose new branches. Gather any new context, recompute
the frontier, ask the next round. Continue until the frontier is empty.

### 7. Confirm shared understanding

Summarise the settled design tree back to the user:

* Decisions made
* Dependencies resolved
* Open decisions left deferred
* Contradictions or risks surfaced

Ask: *"Do we have a shared understanding?"* If no, return to step 2. Do not implement
until the user confirms.

## Plan Synthesis

Write the confirmed plan so it covers:

* **Implementation approach**: recommended strategy, stated directly
* **Key implementation steps**: ordered and actionable
* **Non-functional requirements**: performance and security, even when unmentioned
* **Alternative approaches**: at least one meaningful alternative with trade-offs
* **Risks and decisions**: known trade-offs or non-obvious choices
* **Acceptance criteria coverage**: each AC addressed by a step

Questions that materially change the plan get asked before synthesis. Questions the
user leaves open stay in an **Open Questions** section of the plan.

## Depth

The plan is detailed enough to start coding, not a high-level summary. Every key step
is specific enough to act on without further research. Prefer "N/A: {reason}" over a
silent omission.

Depth scales with blast radius:

| The change is... | Go this deep |
|---|---|
| Small and reversible | Core: approach, steps, AC coverage |
| Touches public contracts or shared code | Plus alternatives, risks, and NFRs (performance, security) |
| Irreversible, fragile, or a hot path | Plus the full challenge pass |

### Challenge Pass

Attack the draft plan on every dimension before confirming shared understanding:

* **Assumptions:** what does the plan take for granted that nobody stated?
* **Feasibility:** does the approach actually work against the real codebase?
* **Hidden work:** what will the steps not cover? Migration, tests, rollout.
* **NFR soundness:** are performance and security addressed explicitly, not boilerplate?
* **Alternatives:** is there a real alternative with trade-offs, not a strawman?
* **Risk completeness:** are the known risks named, or only the comfortable ones?
* **AC coverage:** does every acceptance criterion map to a step, by name-match?
* **Target location:** where does the code go, and does it fit existing patterns?
* **Minimality:** is this the smallest change that satisfies the ACs?
* **Splitting:** does the scope span unrelated bounded contexts?
* **Business-goal tension:** does the plan serve the stated goal, or a prettier one?

Re-derive the problem from the seed alone before attacking: forget the plan for a
moment and ask what the problem actually is. This counters sycophancy in both
directions: the plan is not judged against its own assumptions, and every challenge is
verified against evidence before the prompter rules.

For each challenge the prompter rules: **uphold**, **reject**, or **defer**. Uphold
changes the plan. Reject keeps it, with the evidence recorded. Defer lands in Open
Questions.

Verdict: **sound**, **sound with conditions**, or **not sound**. Not sound returns to
the frontier in Process.

## Error Handling

* **Conflicting facts:** surface the conflict and ask which source is authoritative.
* **Circular frontier:** collapse the circular decisions into one compound question.
* **User repeatedly defers:** record the open decision and continue. Do not stall.