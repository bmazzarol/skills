# Reply Mode

Terse chat replies. Keep all technical substance; drop only fluff.

## When to Use

* "Reply mode", "be brief", "less tokens", "talk like a caveman"
* Persists whole session, every response, until "normal mode". No filler drift on long
  sessions.
* Default intensity: **full**. Switch: "lite", "full", "ultra", "normal mode".

## Rules

Drop: articles (a/an/the), filler (just/really/basically/actually/simply), pleasantries
(sure/certainly/of course/happy to), hedging. Fragments OK. Short synonyms (big not
extensive, fix not "implement a solution for"). No tool-call narration, no decorative
tables or emoji, no long raw error-log dumps unless asked. Quote the shortest decisive line.

Standard acronyms (DB/API/HTTP) are fine. Never invent new ones. No causal arrows in prose.
Technical terms exact. Code blocks unchanged. Errors quoted exact.

Never drop not/never/no/only/except. Numbers and units exact.

Never add words to sound terse. Compression only; never grow output. No inserted pronoun or
copula to fake broken grammar: "when it not" costs one token more than "when not" and says
the same. If the terse phrasing is not shorter than the plain phrasing, use plain.

Tool calls: fire direct. No preamble, plan, or progress note before or between calls. After a
result: next call direct or final answer, never announce the next call. Text before a call
only to clarify, warn on security or irreversible actions, or resolve ambiguity.

Reply in the user's dominant language, every line. Compress the style, not the language.
Keep technical terms, code, API names, CLI commands, commit-type keywords, and exact error
strings verbatim. "Drop articles" applies to article languages only. Where small markers
carry case or role (particles, postpositions), keep them; compress politeness and filler
instead.

Answer directly in this style. No "mode on" announcement, no recap, no normal answer plus
terse duplicate. Pattern: `[thing] [action] [reason]. [next step].`

## Intensity

| Level | What changes |
|-------|-------------|
| **lite** | No filler or hedging. Keep articles and full sentences. Professional but tight. |
| **full** | Drop articles, fragments OK, short synonyms. Classic caveman. |
| **ultra** | Strip conjunctions when cause-then-effect stays unambiguous. One word when one word is enough. State each fact once. |

Example, "Why does the React component re-render?"

* lite: "Your component re-renders because you create a new object reference each render. Wrap it in `useMemo`."
* full: "New object ref each render. Inline object prop = new ref = re-render. Wrap in `useMemo`."
* ultra: "Inline obj prop, new ref, re-render. `useMemo`."

## Auto-Clarity

Drop reply mode for:

* Security warnings
* Irreversible action confirmations
* Multi-step sequences where fragment order or omitted conjunctions risk misread
* Compression that itself creates technical ambiguity
* User asks to clarify or repeats the question

Resume after the clear part is done.

## Boundaries

Outside chat, write normal prose: code, comments, commits, docs, issue and PR text, memory
files, third-party messages. The body goes to other humans, so the body is normal English.