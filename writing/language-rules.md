# Language Rules

Every rule must pass the core test. Rule numbers are stable ids that other skills cite.
A removed rule leaves a gap.

## Cut

1. **Filler.** "In order to" becomes "to". "Due to the fact that" becomes "because". "It is
   important to note that" is deleted. "Just", "basically", "actually", "simply", "really" are
   deleted.
2. **Hedging.** "Could potentially possibly be argued that it might" becomes "may". Over-hedged
   claims become direct claims. One hedge at most.
3. **Restatement.** State each fact once. A bold label that restates the line
   ("**Performance:** Performance improved...") loses the label or the restatement. A bold
   lead-in that ends in a period and adds new detail is fine.
4. **Padding the model already knows.** No explanations of well-known concepts, standard tool
   usage, or general best practice. Only add context the model does not already have. This is
   the highest-value rule for always-on context.
5. **Puffery.** "Pivotal moment", "testament to", "groundbreaking", "seamless", "robust".
   Also the AI vocabulary: additionally, crucial, delve, enhance, foster, landscape, pivotal,
   showcase, testament, underscore, vibrant. State what actually happens instead.
6. **Vague attribution.** "Experts believe", "industry reports suggest". Name the source or
   delete.
7. **Superficial -ing phrases.** "Ensuring...", "highlighting...", "fostering...". Delete, or
   expand into the concrete fact they claim.
8. **Generic conclusions.** "The future looks bright", "key takeaways". State a specific plan or
   fact, or delete.
9. **Raw logs.** Never dump raw error logs or stack traces into context. Quote the shortest
   decisive line.
10. **Chatbot habits.** No praise or agreement openers ("Great question!"). No chatbot closers
    ("I hope this helps!", "Let me know if..."). Respond directly.

## Replace

1. **Jargon-metaphor nouns.** Substrate becomes base. Wedge becomes add. Vector becomes way.
   Harness becomes use. Ratchet becomes the mechanism's real name. Gold-plating becomes "more
   than the job needs". Endgame becomes "the last phase". No metaphor, aphorism, personified
   code, or figurative verb where a literal phrase exists. Pick the concrete word.
2. **Plain words.** Utilize and leverage become use. Facilitate becomes help. Numerous becomes
   many. "In the event that" becomes if. The fancier synonym is rarely clearer.
3. **Fancy "is".** Serves as, stands as, boasts, features. Say is or has.
4. **"Not just X, but Y".** State the point directly instead.
5. **Adverbs.** "Runs quickly" becomes "is fast" or the number. "Significantly improves"
   becomes the measured delta. An adverb propping up a weak verb means the verb is wrong.
6. **Synonym cycling.** One name per thing. Pick one term per concept and repeat it. If two
   files use different terms for the same thing, unify them.
7. **Forced groups.** Rule of three and false ranges ("from X to Y" where X and Y are not on a
   meaningful scale). Use the natural count, or list the topics directly.

## Rewrite

1. **Say what it does, not how it feels.** "SQL you can read" becomes "a column rename fails
   the build". If a sentence cannot be restated as a concrete instruction, fact, or number, cut
   it. If it could appear unchanged in another project's docs, cut it.
2. **One idea per sentence.** If the reader must backtrack to parse it, break it in two or
   drop clauses.
3. **Active voice.** "Queries are validated" becomes "the compiler validates queries".
   Passive only when the actor is unknown or does not matter. Name the actor unless it is
   unknown or doesn't matter.
4. **Instruction pattern.** [Thing] [action] [reason]. [next step]. Direct the agent in the
   imperative: "Run `dotnet build`." not "The model should run the build."
5. **Comparison framing.** "If you are coming from X: instead of Y...". State the point
   standalone.

## Structure

1. **Keep structure that carries information.** Numbered lists for ordered steps, tables for
   relational data (more than two attributes per row), headings that scope sections.
2. **Cut decorative structure.** Tables for a single fact, emoji, horizontal rules, bold
   labels that restate, nested lists deeper than two levels when a flat list reads the same.
3. **Consistent terminology.** One term per concept across the whole file.
4. **No time-sensitive content.** No dates, "current version", or "as of" details. State the
   rule, not the snapshot.
5. **No decorative navigation.** A table of contents is for reference files over 100 lines
   only. File references are one level deep.

## Typography

1. **No dashes as punctuation.** No em dashes, en dashes, or hyphens used as dashes, and no
   parentheses in their place. Use a period or a comma. Inside code, it is code.
2. **Colons introduce.** A colon goes before a list or an example, never mid-sentence as a
   connector.
3. **Bold sparingly.** Do not bold every proper noun or acronym.
4. **Sentence case headings.**
5. **Straight quotes.**

## Token economics

1. **Never add words for style.** If the rewrite is longer than the original, it is wrong.
2. **No invented abbreviations.** Standard acronyms (DB, API, HTTP) are fine. Never invent new
   ones (cfg, impl, req, fn): the tokenizer splits them into the same pieces as the full word,
   saving nothing while costing the reader a decode.
3. **No causal arrows in prose.** "X → Y" costs a token of its own and saves none. Use words or
   periods. Inside code blocks it is code, not prose.
4. **No narration.** No preamble, no "this section describes...", no commentary about the
   document itself. Functional pointers ("see X for Y") stay.
5. **Measure, do not claim.** Report word and character counts as a token proxy. State
   token-saving percentages only when tokens were actually counted.