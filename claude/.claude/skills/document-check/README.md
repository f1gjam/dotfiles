# document-check

A full, interactive review of a whole document, designed so it only has to be done once.

## What it does

1. Reads the entire document end to end before suggesting anything.
2. Lists every problem in one go: contradictions, inconsistencies (names, terms, spelling variant, formats), spelling, grammar, punctuation, professional tone, and stale summaries, headings or cross-references.
3. Splits the findings into mechanical fixes (typos, clear grammar errors) and decisions (conflicting facts, which term to standardise on, tone rewrites, structure), and orders the decisions so the ones that settle others come first.
4. Asks you to approve the mechanical fixes as one list, then asks about each decision one question at a time, showing the current text, every place the answer affects, and the exact replacement wording.
5. After each answer, re-checks the remaining questions and the document: drops questions the answer has settled, updates ones it has changed, and tells you what it affected, before asking the next question.
6. Applies every agreed change in one pass, everywhere it applies, then re-reads the whole document to confirm nothing new was introduced. Runs `markdown-format-check` on Markdown files.
7. Reports the decisions made, the number of mechanical fixes and every place changed.

It never changes a fact, number, owner, date or scope without your agreement, and never picks between conflicting facts on its own.

## Needs

Nothing to install. Optional: `codespell` for an extra mechanical spelling check (`brew install codespell`, check with `codespell --version`). The skill works without it.

## How to run

Ask for it by name ("document check on `report.md`", "/document-check report.md") or say "check this document end to end" or "make this document consistent".

## Inputs and outputs

- Input: the path of the document to check.
- Output: the same document with all agreed changes applied, and a short summary of decisions and changes in the chat.

## Writes anywhere?

Only the local document being checked, and only with the changes you agreed. It never uploads or syncs to Google Drive or anywhere else; use `gdrive-sync` for that separately.

## How it differs from doc-proofread

`doc-proofread` is the quick pass Claude runs automatically after editing any document, fixing wording without asking. `document-check` is the full review you ask for: it covers the whole document and asks you before making any change that is not purely mechanical.
