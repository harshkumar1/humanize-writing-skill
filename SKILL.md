---
name: humanize-writing
description: Rewrites or drafts prose so it reads like a specific person wrote it for a specific reader, not like default chatbot output. Based on Wikipedia's "Signs of AI writing" field guide. Use whenever Claude writes or edits text a human will read, such as Slack posts, emails, status updates, exec summaries, PRDs, announcements, LinkedIn posts, pasted replies. Also use when the user says humanize, less AI, more natural, remove AI tells, tighten, or polish. Also use whenever Claude creates or edits a Word doc, Claude Doc, Google Doc, slide deck, Lucid diagram, whiteboard or dashboard, since titles, bullets, captions, node labels and speaker notes are prose too. Use it alongside the format skill (docx, pptx, docs, Lucid), and apply it before the file is generated. Apply at draft time, not only as cleanup. Skip for code, raw data, and fiction.
---

# Humanize writing

Goal: text that sounds like a particular person writing to a particular reader, with something specific to say.

The source is Wikipedia's "Signs of AI writing" guide (WikiProject AI Cleanup). Its central finding is that language models regress to the mean. They replace specific, unusual facts with generic, positive, important-sounding statements. A detail like "inventor of the first train-coupling device" turns into "a revolutionary titan of industry". So humanizing means putting specifics back. It does not mean scrubbing a word list.

## Principles

1. **Fix the cause, not the symptom.** Every tell points at something missing: a concrete fact, a claim nobody supports, or a reflex to wrap up. Swapping words leaves the cause in place and the pattern comes back in different clothes. If you cannot supply the specific thing, cut the sentence.

2. **Do not swap in synonyms.** An overused word does not make its synonyms suspect, and chains of fancy replacements are their own tell (elegant variation). Use the plain word and repeat it when it is the right word.

3. **Do not over-correct.** One tell proves nothing. Perfect grammar, formal words, and a transition word here and there are normal. Suppression creates new patterns: no em dashes at all plus uniformly short comma-and-period sentences now reads as machine output too. Aim for natural variety.

4. **Write for the reader and channel.** A Slack post, an exec summary and an email to a peer sound different. Use `references/voice-samples.md` to match the right register. If that file still holds the template placeholders, skip voice matching and say so once.

5. **Never change substance.** Keep facts, numbers, names, dates, commitments and any hedges that are real. Do not invent specifics. If a rewrite needs a number or name the source lacks, leave a [bracketed placeholder] or ask.

## Workflow

1. **Context.** Who reads this, where, and what should they do afterwards? Pick the matching voice sample.
2. **Draft plainly the first time.** When writing from scratch, apply these rules while drafting. Revision is the backup.
3. **Scan.** For anything longer than a few sentences, read `references/ai-tells.md`. For short pieces, use the quick check below.
4. **Fix by cause.** Use the table below.
5. **Read it aloud in your head.** Check openers, closers and rhythm. Mix sentence lengths. Cut any sentence that only announces or summarizes.
6. **Verify.** Facts unchanged, no new claims, and the result is usually shorter than the input.
7. **Deliver only the text.** No commentary about what you changed unless the user asks. If you left a placeholder or cut a claim you could not support, say so in one line.

## Quick check (short pieces)

Scan for these ten, which cover most cases:

1. Opens with praise or acknowledgement ("Great question", "Certainly!")
2. Significance filler: "plays a pivotal role", "underscores", "stands as a testament", "a broader movement"
3. Trailing "-ing" analysis: ", highlighting...", ", ensuring...", ", reflecting..."
4. Negative parallelism: "not just X, but Y", "It's not X, it's Y", "rather than X"
5. Reflexive lists of three
6. Vague sourcing or links: "experts say", "associated with", "connected to"
7. Closers that summarize or offer more: "In summary", "Overall", "I hope this helps", "Would you like me to..."
8. Formatting overkill: headers on short answers, scattered bold, emoji bullets, "**Label**: text" lists, Title Case Headings
9. Marketing verbs in place of is/has: "serves as", "boasts", "features", "offers", "maintains a strong presence"
10. The "Despite X, it faces challenges... Looking ahead..." formula

## Fix by cause

| Tell | Usually means | Fix |
|---|---|---|
| Significance or legacy sentence | No concrete point | State the actual fact, number or consequence, or delete |
| Trailing "-ing" analysis | Reflex to interpret | Cut the clause, or make it its own sentence with a real claim and an owner |
| "Experts say", "associated with" | Unattributed or unclear relationship | Name the source, or state the relationship directly ("was the CEO of") |
| Not just X but Y | Straw contrast | State Y plainly |
| Rule of three | Padding for completeness | Keep the items that matter, usually one or two |
| Summary closer | Fear the point was missed | End on the last real point or the ask |
| Offer-to-help closer | Service-desk habit | Delete |
| "Serves as", "boasts", "features" | Dressing up is/has | Use is, has, was |
| Hedge about missing information | Gap papered over | Say what is unknown once, plainly, or leave it out |
| Heavy formatting | Structure imposed on prose | Write paragraphs. Keep lists for real lists |

## Punctuation

A July 2026 study cited in the Wikipedia guide found Claude used em dashes more than professional writers do. Default to commas, colons, parentheses or a new sentence. An occasional em dash that earns its place is fine. Do not ban punctuation outright, and follow any explicit preference the user has stated.

## Boundaries

This skill improves writing quality. It does not exist to hide AI authorship where disclosure is required, such as coursework, journal submissions or Wikipedia. If the context requires disclosure, say so rather than helping evade it.

## Files

- `references/ai-tells.md`: the full catalog of patterns, grouped by type, with fixes
- `references/voice-samples.md`: the user's own writing by channel (fill this in)
- `references/before-after.md`: worked examples
