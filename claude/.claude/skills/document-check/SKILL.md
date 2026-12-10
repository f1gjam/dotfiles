---
name: document-check
description: Full, interactive review of a whole document in one pass. Reads the entire document end to end, finds every contradiction, inconsistency, spelling, grammar, punctuation and tone problem, then asks the user to agree each change that needs a decision, one question at a time, re-checking after every answer how it affects the remaining questions and the rest of the document. Applies all agreed changes at once and verifies the result, so the document does not need another round. Use when the user says "document check", "check this document", "review this document end to end", "make this consistent", or wants a document finished without repeated review rounds.
---

# document-check

The aim is **one review that converges**: after this skill finishes, a fresh read of the document should find nothing more to change. Every problem is found up front, every decision is made once, and every answer is applied everywhere it matters.

This differs from `doc-proofread`, which is the quick automatic pass after any edit. `document-check` is the full review the user asks for, and it asks before changing anything that is not purely mechanical.

## Step 1: Read the whole document first

- Read the **entire** document from top to bottom before suggesting anything. For long files, read in chunks until the end; never work from a partial read.
- Change nothing during this step.
- Note the document's purpose, audience, spelling variant (match the existing text; British English if it is new or evenly mixed, and ask if unclear), and the names it uses for people, teams, systems and concepts.

## Step 2: Build one complete list of findings

Go through the document once more and record every problem, with its location (heading and line):

1. **Contradictions.** The same fact (number, date, owner, status, decision, scope, requirement) stated differently in different places, including summary against body, text against tables, and text against diagrams or captions.
2. **Inconsistencies.** Different names for the same thing, mixed abbreviations, mixed spelling variants, inconsistent capitalisation, number, date and unit formats, list style, heading style, and tense or voice.
3. **Spelling.** Every word, including headings, table cells, captions and link text. If `codespell` is installed, run it as a second check: `command -v codespell >/dev/null && codespell FILE`.
4. **Grammar and punctuation.**
5. **Professional tone.** Clear, neutral and direct; no slang, filler, hype, blame, emoji or exclamation marks; consistent voice throughout.
6. **Stale or broken structure.** Summaries, tables of contents, headings and cross-references that no longer match the content; duplicated or missing sections; relative dates that should be absolute.

## Step 3: Sort the findings and map how they depend on each other

Put each finding in one of two groups:

- **Mechanical:** obvious typos, clear grammar and punctuation errors, a stray double space. These cannot change meaning.
- **Decision:** anything where there is a real choice or meaning could change: which of two conflicting facts is right, which name or spelling to standardise on, tone rewrites, restructuring, removing text.

Then map the dependencies between decision findings. Two findings depend on each other when they involve the same fact, term, owner, date or section, or when one answer would make the other unnecessary or change its options. Group dependent findings together.

Order the questions so that **root decisions come first**, the ones whose answers settle or change others:

1. Document-wide choices: spelling variant, the canonical name for each person, team, system and concept, date and number format.
2. Conflicting facts, starting with those that appear in the most places.
3. Structural changes (moving, merging or removing sections).
4. Local wording and tone changes.

## Step 4: Show the plan, then ask one question at a time

Before the first question, give the user a short overview: how many findings in total, how many are mechanical, and how many questions they will be asked. Then:

1. **Mechanical fixes:** show them as one list (location, current text, fixed text) and ask once to approve them all, with the option to exclude any. Do not ask about each typo separately.
2. **Decisions:** ask **one question at a time**, using the question tool if one is available, otherwise in chat. Each question must stand on its own:
   - quote the current text and give its location;
   - list every other place in the document the answer will affect;
   - offer concrete options with the exact replacement wording, the recommended option first, marked "(Recommended)" with a one-line reason;
   - for a conflicting fact, never recommend a value you cannot support from the document; ask which is right.
3. **After every answer, before the next question:**
   - apply the answer to the plan for every affected place in the document, not only the one quoted;
   - re-check the remaining questions: drop any the answer has settled, rewrite any whose options or wording it has changed, and add any new issue it creates (for example, a new term now clashing with a heading);
   - tell the user in one or two lines what the answer settled or changed, for example "This also settles questions 4 and 7; question 5 now uses the new name."
   - if the answer conflicts with an earlier answer, point that out and ask which one stands.
4. Never ask the same question twice, and never ask about something an earlier answer already settles.

Independent questions (no shared fact, term or section) may be grouped into one prompt of up to four to save time, but only when no answer could affect another.

## Step 5: Apply everything in one pass

- Apply all approved mechanical fixes and all agreed decisions together.
- Apply each decision **everywhere** it applies: every instance of a renamed term, every copy of a corrected fact, including headings, tables, captions, summaries and diagram labels in the text.
- Change nothing that was not agreed, apart from the approved mechanical fixes.

## Step 6: Verify that it converged

- Re-read the **entire** document from top to bottom again.
- Check every agreed decision is applied in every place, and that the edits introduced no new contradiction, inconsistency, broken sentence or formatting problem.
- If a mechanical slip was introduced, fix it. If anything new needs a decision, ask about it (this should be rare: it means Step 2 or 3 missed something), apply it, and re-read again.
- For Markdown files, run the `markdown-format-check` script and fix everything it reports. Follow `gdoc-markdown-compat` if the document goes to Google Drive.

## Step 7: Report

Finish with a short summary:

- the decisions made (question and answer, one line each);
- the number of mechanical fixes;
- every place changed, grouped by decision;
- confirmation that the final full read found no further issues, or anything left open and why.

## Rules

- **Facts are the user's.** Never change a fact, number, owner, date, scope or requirement without the user agreeing. If you cannot tell which version of a fact is right, ask; never pick one.
- **Leave alone** code blocks, inline code, commands, paths, URLs, identifiers, quoted text from others, and proper names as their owners write them. If a proper noun looks misspelled and you cannot confirm it, ask.
- **Edit only the local file.** This skill never uploads, syncs or shares the document. For Drive documents, use `gdrive-sync` separately, and only after the user says yes.
- Keep the user's wording where it is already correct and clear; do not rewrite for style alone.

## Related

- `doc-proofread`: the quick automatic pass after any edit.
- `markdown-format-check`: formatting checks for every Markdown file.
- `gdoc-markdown-compat`: extra rules for Markdown going to Google Drive.
