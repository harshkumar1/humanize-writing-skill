# humanize-writing

A Claude skill that makes prose read like a specific person wrote it for a specific reader, instead of default chatbot output. It covers chat replies, emails, Slack posts, docs, slide decks, and the text inside diagrams such as Lucid.

It is built on Wikipedia's field guide [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (WikiProject AI Cleanup). The guide's core finding is that language models replace specific facts with generic, positive, important-sounding statements. So the skill restores specifics and cuts filler. It does not scrub a word list or try to beat detectors.

## Contents

```
humanize-writing/
├── README.md                    # this file (for humans, not loaded by Claude)
├── SKILL.md                     # principles, workflow, quick check, fix table
└── references/
    ├── ai-tells.md              # full catalog of patterns with fixes
    ├── before-after.md          # worked examples
    └── voice-samples.md         # your own writing by channel (fill this in)
```

## Install

1. In Claude, open the `.skill` file and use the **Save skill** button, or add the skill through your organization's skill or plugin settings.
2. A `.skill` file is a zip archive. To work from the folder, rename it to `.zip` and unpack it.

## Make it apply automatically

Skills load when Claude judges the task matches the skill description. That is usually reliable but not guaranteed. For dependable behavior, add a standing instruction.

**Where:** Settings, under **Instructions for Claude** (on mobile: **Profile**). Changes apply to new conversations only, so test in a fresh chat.

**Paste this:**

```
Whenever you create or edit a document, slide deck, diagram (including Lucid), whiteboard, email or message, apply the humanize-writing skill to all the text before generating the file. Write plainly and specifically: no filler openers, summary closers, inflated significance or offers to help.
```

Notes on the wording:
- The skill name must match the installed `name` in `SKILL.md`, which is `humanize-writing`.
- Applying the skill before the file is generated is what puts clean text into slide titles, bullets and diagram labels.
- The second sentence has no scope limit, so it also shapes ordinary chat replies. To limit it to deliverables, add "in anything you create" after "specifically".
- Add other artifact types you use (dashboards, spreadsheets with prose, and so on) to the list.

**Team-wide:** an organization admin can publish the skill org-wide or include it in a plugin. Individual users can still add the instruction above for themselves.

## Personalize it

`references/voice-samples.md` ships as an empty template. Until you fill it in, Claude produces cleaner writing but does not match your voice.

- Paste 3 to 5 unedited samples per channel (short chat, status updates, emails, long docs).
- Prefer writing from before you used AI tools heavily, since style drifts toward the tools you use.
- Remove or fake anything confidential. Rhythm and word choice are what matter.
- Do not commit real or confidential samples to a public repo. Keep a private fork, or leave the file as the template in version control and fill it in locally.

## Limits

- Triggering is a model judgment, so a short or simple request may skip the skill. Say "humanize this" to force it.
- The guide is descriptive, and the patterns shift with each model generation. The word lists in `references/ai-tells.md` are a snapshot from late 2026. Revisit the source page every few months and update.
- One sign proves nothing. The guide itself warns that detectors have real error rates and that human judgment is near chance, so the skill targets reader quality, not detection scores.
- It does not exist to hide AI authorship where disclosure is required, such as coursework, journals or Wikipedia.
- Fiction tells and Wikipedia-specific markup are out of scope.

## Source and attribution

Patterns are distilled from Wikipedia:Signs_of_AI_writing, an advice page by WikiProject AI Cleanup. Wikipedia text is available under CC BY-SA, so keep this attribution if you redistribute the catalog.
