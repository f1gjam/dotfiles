---
name: doc-proofread
description: Proofread any document you create or edit (Markdown, text, Word-style docs, emails, Slack or ticket text, README files) for professional tone, spelling, grammar and punctuation, then re-read the whole document to remove contradictions and conflicting wording or messaging, before finishing the task. Use after writing or editing any document, and whenever the user asks to "proofread", "check spelling", "check grammar", "make it sound professional" or "tidy the wording".
---

# doc-proofread

Every document you create or edit gets a proofreading pass **before you say the task is done**. This covers prose meant for people: documents, READMEs, summaries, status updates, emails, Slack messages, ticket text and comments. It does not cover code, commands, logs or data files, except their comments and user-facing strings when you wrote them.

## The pass

Read the whole text you wrote or changed, line by line, and fix:

1. **Spelling.** Every word, including headings, table cells, captions and link text. Use one spelling variant throughout: match the document's existing variant; for a new document use British English (`organise`, `colour`, `summarise`).
2. **Grammar.** Subject-verb agreement, tense kept consistent, complete sentences, correct articles and plurals, no missing or doubled words.
3. **Punctuation.** Correct apostrophes (`its` / `it's`), consistent list punctuation, no doubled spaces or stray characters, consistent capitalisation of headings.
4. **Professional tone.**
   - Clear, neutral and direct. Short sentences, active voice.
   - No slang, filler, hype, sarcasm, emoji or exclamation marks (unless the user asks for them).
   - No blame or emotive wording about people or teams; describe facts and next steps.
   - Same name for the same thing throughout (teams, systems, products).
5. **Consistency.** Numbers, dates and units written the same way everywhere; dates absolute (`30 November 2026`, not "next Monday").

## Full re-read (always)

After the line-by-line pass, **re-read the entire document from top to bottom**, not just the parts you changed. Do this every time, even after a small edit. Check that:

- **No contradictions.** The same fact (number, date, owner, status, decision, scope) is stated the same way everywhere, for example in the summary, the body, tables and conclusions.
- **No conflicting wording or messaging.** Recommendations, risks, statuses and conclusions agree with each other; one section doesn't say "on track" while another says "at risk".
- **Consistent terminology.** One name per team, system, product or concept, and the same abbreviation throughout.
- **Consistent tone and voice** from start to finish, including new text sitting next to old text.
- **Nothing stale.** Headings, summaries, tables of contents and cross-references still match the content after your edits.

Fix any wording that conflicts. If two statements conflict on a **fact** and you can't tell which is right, don't pick one: ask the user.

Then, if `codespell` is installed, run it as a second check on the files you changed:

```bash
command -v codespell >/dev/null && codespell FILE...
```

Fix any real misspellings it reports; ignore hits on code, identifiers or proper nouns.

## Rules

- **Keep the meaning.** Fix wording only. Don't add, remove or change facts, numbers, owners, dates, scope or requirements.
- **Leave alone:** code blocks, inline code, commands, paths, URLs, identifiers, quoted text from others, and product or proper names as the owner writes them. If a proper noun looks misspelled and you can't confirm it, ask.
- **Text you are editing for the user:** if the changes go beyond spelling and grammar (rewording for tone), tell them briefly what you changed.
- For Markdown files, run `markdown-format-check` as well, after this pass.

## Related

- `markdown-format-check`: formatting checks for every Markdown file.
- `gdoc-markdown-compat`: extra rules for Markdown going to Google Drive.
