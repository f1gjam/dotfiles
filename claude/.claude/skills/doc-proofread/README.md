# doc-proofread

Makes sure every document Claude or Copilot creates or edits reads professionally and has correct spelling, grammar and punctuation.

## What it does

A proofreading pass, done by the model, on all prose it wrote or changed:

- spelling (one variant per document; British English for new documents)
- grammar and punctuation
- professional tone: clear, neutral, direct; no slang, filler, emoji or blame
- consistent names, numbers and dates

It then always re-reads the whole document, not only the edited parts, to make sure it has no contradictions or conflicting wording or messaging, uses the same terms throughout, and has no stale summaries or headings. Where two statements conflict on a fact and the right one isn't clear, it asks rather than guessing.

It keeps the meaning: facts, numbers, owners, dates and scope are never changed. Code, commands, paths, URLs and quoted text are left alone. If `codespell` is installed, it is run as an extra spelling check.

## Needs

Nothing to install. Optional: `codespell` for an extra mechanical spelling check (`brew install codespell`, check with `codespell --version`). The skill works without it.

## How to run

Claude and Copilot run it after creating or editing any document (see `~/.claude/CLAUDE.md`). You can also ask "proofread this", "check the spelling and grammar" or "make this sound professional".

## Inputs and outputs

- Input: the document or text that was written or edited.
- Output: the same document with wording fixed. If wording was changed for tone, a short note of what changed.

## Writes anywhere?

Only the document being proofread, which is already being edited as part of the task. Nothing else.
