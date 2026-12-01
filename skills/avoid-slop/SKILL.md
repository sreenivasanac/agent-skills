---
name: avoid-slop
description: Strip AI writing tells from prose. Use when drafting, editing or reviewing text a person will read as writing (posts, essays, emails, docs, READMEs, social copy, cover letters), or when the user says de-slop, humanize, "sounds like AI" or "sounds like ChatGPT". Not for code or for short chat answers.
---

# Avoid slop

Readers recognise these patterns and stop trusting the text around them. Avoid them while drafting, then run the final check before delivering.

When editing someone else's draft, keep their meaning and voice and change only the patterns. When a pattern goes, restructure the sentence; don't swap in its sibling (an em dash for a spaced hyphen, "not X but Y" for "rather than X, Y").

## Punctuation and formatting

- No em dashes. Use a comma, semicolon, colon, parentheses or a new sentence.
- Straight quotes and apostrophes (' and "), and no non-breaking spaces, in any text the user will paste elsewhere.
- Sentence-case headings, never Title Case.
- Bullets by default; numbers only when the order matters. Don't turn connected reasoning into a list.
- Don't give every bullet the same shape, such as a bold label, a colon and one sentence.

## Structures

- **Contrast formula.** "It's not X, it's Y." "X isn't the problem. Y is." "Not because X, but because Y." "The question isn't X, it's Y." "Not just X but also Y." "Stops being X and starts being Y." State Y. Keep the contrast only when the reader really does believe X.
- **Negative listing.** "It wasn't X. It wasn't Y. It was Z." State Z.
- **Dramatic fragments.** "Speed. Quality. Cost." "That's it. That's the tradeoff." Write full sentences and let the content carry the weight.
- **Rhetorical setups.** "What if I told you...", "Here's what I mean:", "Think about it:", and a question answered in the next breath ("The result? Chaos."). Make the claim.
- **Quotable closers.** A paragraph that ends on a short line restating itself. If it sounds like a pull quote, cut it. Same for permission-granting endings ("And that's okay.").
- **Reflexive triplets.** Three adjectives or three items out of habit. Use as many as you have; two is often enough.
- **Uniform rhythm.** Three sentences of matching length in a row, or paragraphs that all have the same size and arc. Break one.
- **False agency.** "The data tells us", "the decision emerges", "the culture shifts", "the market rewards", "a complaint becomes a fix". Name who did it: "the team fixed it that week". Passive voice is fine when the actor is unknown or beside the point; otherwise put the actor first.
- **Narrator from a distance.** "Nobody designed this." "People tend to..." Put the reader in the scene: "You don't sit down one day and decide to..."
- **Signposting.** "The rest of this post explains", "Let me walk you through", "In this section we'll", "As we'll see". Delete it and move on.
- **Wh- openers as a crutch.** "What makes this hard is..." becomes the name of the constraint.

## Phrases

Delete these, or replace them with the specific thing they stand in for.

- **Throat-clearing:** "Here's the thing:", "Here's why/what...", "It turns out", "The truth is", "The uncomfortable truth is", "The reality is", "Let me be clear", "At its core", "At the end of the day", "When it comes to", "It's worth noting", "It's important to note".
- **Emphasis crutches:** "Full stop.", "Period.", "Let that sink in.", "Make no mistake", "This matters because".
- **Intensifiers and sincerity markers:** really, just, literally, genuinely, honestly, simply, actually, truly, deeply, fundamentally, inherently, crucially, importantly. If the sentence is weaker without the word, fix the sentence.
- **Hedges:** might, perhaps, potentially, and stacks like "may potentially". Hedge only where the uncertainty is real, once, and say what is uncertain.
- **Vague declaratives:** "The implications are significant", "The stakes are high", "The reasons are structural". Name the implication, the stake, the reason.
- **Telling instead of showing:** "This is genuinely hard", "This is what leadership actually looks like".
- **Lazy extremes:** every, always, never, everyone, nobody, when not literally true.
- **Stock transitions:** Furthermore, Moreover, Additionally. Usually the sentence needs no connector, or needs a more exact one.
- **Business jargon:** navigate, unpack, lean into, landscape, game-changer, double down, deep dive, circle back, moving forward, on the same page. Use the plain word.
- **Cute meta:** "Plot twist:", "Spoiler:", "Hint:", "a feature, not a bug", "but that's another post".

## Examples

> Here's the thing: building products is hard. Not because the technology is complex. Because people are complex. Let that sink in.

> Building products is hard. The technology is manageable; the people are not.

> It turns out that most teams struggle with alignment. The uncomfortable truth is that nobody wants to admit they're confused. And that's okay.

> Teams struggle with alignment because few people will say they're confused.

> What if I told you that the best teams don't optimize for productivity? Here's what I mean: they optimize for learning. Think about it.

> The best teams optimize for learning over productivity.

> Speed. Quality. Cost. You can only pick two. That's it. That's the tradeoff.

> Of speed, quality and cost, you get two.

## Final check

Reread the draft once, looking only for these:

- an em dash or curly quote
- "not X, it's Y" in any form
- an opener that announces the point, or a closer that restates it
- an intensifier, or a hedge with no real uncertainty behind it
- an abstraction doing a person's job as the subject of a sentence
- a group of three, a run of same-length sentences, or a stack of fragments
- a sentence that says something is important without saying what it is

Sources: the user's own "Avoid LLM patterns" note and Hardik Pandya's Stop Slop (MIT, github.com/hardikpandya/stop-slop).
