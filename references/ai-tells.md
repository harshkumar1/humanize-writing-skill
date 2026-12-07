# AI writing tells: catalog and fixes

Distilled from Wikipedia:Signs of AI writing (WikiProject AI Cleanup advice page, revision of late 2026). The page is descriptive, not prescriptive. These are signs of a possible problem, not the problem itself. Several signs shift with each model generation, so treat the word lists as a snapshot.

Scope: informational and business prose. Fiction tells (stock character names, atmospheric clichés) are not covered, and neither are Wikipedia-only items (wikitext, citation markup, AfC drafts).

## Contents

1. Why the patterns exist
2. Content-level tells
3. Sentence-level tells
4. Vocabulary by era
5. Formatting tells
6. Chatbot-to-user leakage
7. Weak signals: do not fix on their own
8. What humans do more often

---

## 1. Why the patterns exist

Models predict the statistically likely next word, so output drifts toward what applies to the widest range of cases. A further round of tuning on human feedback pushes it toward broadly palatable prose. Result: rare, specific, nuanced facts get replaced with common, positive, generic ones, and the subject becomes "simultaneously less specific and more exaggerated". Every fix below comes back to the same move: restore the specific thing, or cut.

---

## 2. Content-level tells

These are the most important, because they are not cosmetic. Fixing them needs real information.

### Inflated significance and legacy
Sentences claiming an arbitrary detail represents or contributes to something bigger.
- Watch for: stands/serves as, is a testament/reminder, a pivotal/crucial/vital/key role or moment, underscores/highlights its importance, reflects broader, symbolizing its enduring, setting the stage for, marks a shift, key turning point, evolving landscape, focal point, indelible mark, deeply rooted.
- Shows up even on mundane topics, sometimes with a hedge first ("while minor, it matters because...").
- Fix: say what happened and what changed. "The migration cut deploy time from 40 to 12 minutes" beats "a pivotal step in the evolving deployment landscape".

### Claims of influence on "discussions" or "debates"
- Watch for: has shaped conversations about, sparked debate about, contributed to wider discussions about, often with three topics listed.
- Fix: name who discussed what, or delete.

### Superficial trailing analysis
A present-participle phrase bolted to the end of a sentence that interprets it.
- Watch for: highlighting, underscoring, emphasizing, ensuring, reflecting, symbolizing, contributing to, cultivating, fostering, encompassing, enhancing, valuable insights, align/resonate with.
- Newer tools attach this to named sources ("Roger Ebert highlighted the lasting influence") whether or not the source said it.
- Fix: cut the clause. If the interpretation matters, give it its own sentence with an owner and evidence.

### Vague attribution and overgeneralized opinion
- Watch for: industry reports, observers have cited, experts argue, some critics argue, several sources (when one or two exist), "such as" before a list presented as incomplete.
- One source presented as a consensus.
- Fix: name the source and what it said, or drop the claim.

### Vague connection words
Rather than stating a relationship, text gestures at it.
- Watch for: in connection with, connected to, in association with, associated with, "began his career as" for "was".
- Fix: state it. "Jane Doe taught science at Example University."

### Emphasis on notability, coverage and sources
Proving importance by pointing at media coverage or where something is listed, rather than saying what it contains.
- Watch for: independent coverage, regional/national outlets, cited/featured/profiled in, "the record lists...", "his profile identifies him as...", maintains an active/strong digital or social media presence.
- Fix: replace "was covered widely" with the single most telling thing the coverage said. Drop presence claims.

### Hedging disclaimers about missing information
Models flag gaps in what they know, and pair the flag with speculation. Newer pattern (2026): corrective framing.
- Watch for: while specific details are limited/scarce, not widely documented, based on available information, in the sources provided, [claim] should be treated as X rather than Y, does not by itself establish, should not be confused with. Older form: "it's important to note".
- Fix: state what is known. If something is genuinely unknown, say so once, plainly, and move on.

### "Challenges and future outlook" formula
- Watch for: "Despite its [positive words], X faces several challenges...", "Despite these challenges...", closing paragraphs on future prospects with vague optimism.
- The formula is the tell, not the mention of challenges.
- Fix: name the actual problem with a number or example. Skip the speculative ending.

### Summary closers
- Watch for: In summary, In conclusion, Overall, restating a paragraph's point in its last sentence, a "Conclusion" section on a short piece.
- Fix: end on the last real point or the ask.

---

## 3. Sentence-level tells

### Avoiding "is" and "has"
- Watch for: serves as, stands as, marks, functions as, operates as, represents, boasts, features, maintains, offers, refers to (when opening a definition).
- Measured: a drop of over 10% in "is/are" in academic writing in 2023. AI "copyedits" often make this swap.
- Fix: use is, are, has, was.

### Negative parallelism
Three forms, plus a reversed one that is more common in recent output.
- "Not only X, but also Y" and "It's not just X, it's Y"
- "It's not X, it's Y" and "no X, no Y, just Z"
- "However"-style contrast across two sentences
- Reversed: "Rather than X, it does Y", "Y rather than X"
- Fix: state Y. Keep a contrast only when someone actually believes X.

### Rule of three
Triplets of adjectives, short phrases or list items, used to make shallow analysis look thorough. Stronger when it appears in places people rarely embellish (commit messages, quick replies).
- Fix: keep what matters. Two items or one is often right. Uneven lists read as human.

### Defining the title as an entity
"Historic churches of Lamont County refers to the churches..." Opening by explaining the topic's name.
- Fix: open with the point.

### Elegant variation
Avoiding repeated words, so one thing is called five different names across a passage.
- Fix: repeat the plain noun. Non-native writers sometimes do this too, so it is a weak signal alone.

### Rhythm
- The newest generation reportedly writes in a tight 8 to 20 word band with heavy comma and period use. Uniform short sentences are now a tell.
- Earlier models used em dashes heavily, often with spaces around them and in places where a comma or colon fits better. Models trained to avoid them now over-rely on commas and periods, which is itself a signal.
- Fix: vary length on purpose. Allow a long sentence that carries a real chain of reasoning, and a very short one for emphasis. Use colons and parentheses when they are the natural choice.

---

## 4. Vocabulary by era

A single word proves nothing. A dense cluster is one of the strongest signals. Overuse of a word does not make its synonyms suspect, and context matters ("underscore" can be a literal character).

- **2023 to mid-2024:** Additionally (opening a sentence), boasts, bolstered, crucial, delve, emphasizing, enduring, garner, intricate/intricacies, interplay, key, landscape (abstract), meticulous, pivotal, underscore, tapestry (abstract), testament, valuable, vibrant
- **Mid-2024 to mid-2025:** align with, bolstered, crucial, emphasizing, enhance, enduring, fostering, highlighting, pivotal, showcasing, underscore, vibrant
- **Mid-2025 to mid-2026:** emphasizing, enhance, highlighting, showcasing, plus the coverage and notability phrasing in section 2
- **Mid-2026 on:** challenge, clearer, dependable, echoed, foster, leverage, matters, multifaceted, practical, prioritize, quietly, steady, universally
- **Older promotional register (mostly faded):** nestled, in the heart of, rich, profound, groundbreaking, renowned, diverse array, natural beauty, commitment to
- **Grok idiom:** causal, empirical, correlate, underscore

Handling: if a draft has several from the same era, rewrite the sentences, not just the words. Replace with a plain verb or a concrete detail.

---

## 5. Formatting tells

- Title Case in headings instead of sentence case
- Bold scattered through prose, sometimes as literal asterisks
- Vertical lists with inline headers ("**Label**: explanation")
- Emoji at the start of headings or bullets
- Headers and lists on short answers that should be a paragraph
- Headings in "X and Y" form, especially "Awards and recognition"
- Markdown pasted into places that do not render it, horizontal rules as dividers
- Curly quotes and apostrophes (context dependent; fine in most business writing, so ignore unless the destination needs straight quotes)

Fix: match the destination. Slack and email want short paragraphs and rare bold. A doc may justify headings. Use a list only when the items are parallel and separable.

---

## 6. Chatbot-to-user leakage

Text meant for the person prompting that ends up in the deliverable.

- Openers: Certainly!, Of course!, Great question, You're absolutely right!
- Closers: I hope this helps, Let me know if..., Would you like me to..., Is there anything else, here is a more detailed breakdown
- Notes to self left in the output: "check before submitting", "add your link here"
- Fill-in-the-blank brackets never filled
- Prompt refusals and "as an AI language model"
- Knowledge-cutoff disclaimers ("as of my last update")
- Service-desk tone: "I carefully reviewed", "apologies for any inconvenience", "please point out specific issues and I will resolve them"
- Narrating compliance and process: "revised for clarity and flow", "ensured it adheres to guidelines", "while preserving the original meaning", "added sourced content". Humans say what changed ("added the Q3 numbers"), not that they behaved well.

Fix: delete. In a deliverable, start with the content and stop when it is done.

---

## 7. Weak signals: do not fix on their own

The guide lists these as ineffective or weak indicators. Rewriting them alone makes text worse.

- Perfect grammar
- A mix of casual and formal registers
- Plain or "bland" prose
- Formal or academic vocabulary in general (only specific words are tells)
- Transition words in isolation (Additionally, Consequently, Notably are fine in moderation)
- Unsourced content, or correct formatting

Also: human ability to spot AI text is close to chance, and detector tools have real error rates. Do not tune writing to beat a detector. Tune it for the reader.

---

## 8. What humans do more often

Observed as more common in human-written text than AI text:

- Simple "is" and "has" phrases ("there is a", "it has a")
- Plain words over stiff or euphemistic ones: wrote (not authored), moved (not relocated), used (not utilized), tried (not attempted), died (not passed away)
- Definite or superlative statements when true: the first, the only, one of the best
- Qualifiers and intensifiers: very, perhaps, tends to
- Isolated wordy phrases: as a result of, in order to, the fact that
- Specific, unusual details that a generic summary would drop
- Writing that stays consistent in style over time and across contexts

Use these as a target when rewriting: plain verbs, real specifics, committed claims where the evidence supports them, honest qualifiers where it does not.
