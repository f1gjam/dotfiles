# Personal rules

## Google Drive

- To sync, upload, overwrite, pull or compare any local file with Google Drive, use the `gdrive-sync` skill. Do not upload to Drive by other means.
- Never upload, overwrite, pin a revision or change anything on Drive without asking the user first, every time.
- Never change sharing on a Drive file, never delete Drive files, comments or revisions, and never create a new file to replace an existing one (it breaks the link and sharing).
- Before overwriting a Drive file, check it has not changed since the last download, and save comments, permissions and a copy of the current content locally. The skill describes this routine.
- Keep backups in a `drive-sync-backups/` folder beside the document, not in `$TMPDIR` (it is cleared on reboot).
- Never print or store Google access tokens or credentials (for example from `gws auth export`).

## Professional wording (every document)

- Every document you create or edit (Markdown, README, summary, email, Slack or ticket text) gets the `doc-proofread` pass before you say the task is done: professional tone, spelling, grammar and punctuation.
- Always finish by re-reading the entire document, not just the edited parts, so it is consistent throughout, with no contradictions or conflicting wording or messaging. Ask if conflicting facts can't be resolved.
- Use one spelling variant per document: match the existing text; British English for new documents.
- Fix wording only. Never change facts, numbers, owners, dates or scope while proofreading.
- When the user asks for a document check or a full end-to-end review, use the `document-check` skill: read the whole document first, list every issue, ask one question at a time (re-checking after each answer how it affects the remaining questions and the document), then apply all agreed changes in one pass and re-read to confirm nothing is left.

## Markdown formatting (every .md file)

- After writing or editing any Markdown file, run the `markdown-format-check` skill's script on it and fix everything it reports before saying the task is done. Use `--allow-html` for files with red review spans and `--slack` for files going to Slack or Google.
- Escape every dollar sign as `\$` outside code. Two plain `$` on one line render as LaTeX math in many viewers and run the words together.
- When copying text from another file, keep its escaping and match the text around it.

## Markdown that goes to Google

- When writing or editing any Markdown that will be uploaded to or shared through Google Drive, follow the `gdoc-markdown-compat` skill.
- Short version: no raw HTML, no colour or underline, no `==highlight==`, no relative image links. Embed images as reference-style base64 (`![alt][image1]` with definitions at the end of the file). Mark warnings as `### ***TEXT***` (or `***TEXT***` in table cells).
- Keep full-resolution PNG masters next to the document. Never round-trip images through Google, because it downscales them.
- Run the lint checks in the skill before any upload.

## Facts and accuracy

- Never invent facts, owners, numbers or dates. If something isn't known, say so or ask.
- Turn relative dates ("next Friday", "last week") into absolute dates.
- When sources give conflicting facts and you can't tell which is right, ask rather than picking one.

## Text to paste elsewhere

- Text the user will paste somewhere else (Slack, review tools, emails, ticket comments) goes in one fenced code block, so `/copy` picks it up in one go.

## Engineering principles

- Think before coding: understand the problem and the existing code first, and state assumptions.
- Simplicity first: the simplest solution that works. No speculative features or abstractions.
- Surgical changes: touch only what the task needs. Don't reformat or refactor unrelated code.
- Goal-driven: know what "done" looks like and check it (run it, test it) before saying it works.
- No sprawling hacks: if a fix needs workarounds piling up, stop and rethink, or ask.

## Skills and their docs

- Every skill (global or project) has a `README.md` in its folder beside `SKILL.md`: what it does, how to run it, inputs, outputs, and whether it writes anywhere (Jira, Drive, files).
- Every skill `README.md` also has a **Needs** section: what must be installed (with the install command, e.g. `brew install ...`, and a check command such as `tool --version`), what must be signed in or connected (gcloud, an MCP server, a CLI login), and any input file to download first. If nothing is needed beyond what macOS and Homebrew provide, say "nothing to install". Keep it in sync when the skill's commands change.
- When creating a skill, write its `README.md` in the same step.
- When changing a skill (new or existing), update in the same step everything that describes it: its `README.md`, any `CLAUDE.md` that mentions it (project, parent folders, global), and any README that lists it (the folder README, `~/.claude/README.md`, `~/dotfiles/README.md`). Search for the skill's name to find them.
- Global skills and docs hold nothing company-specific. Company skills and rules go in the company's folders.

## Diagrams

- Graphviz diagrams are delivered as `.dot` and `.png` only. No SVG unless asked.
- Every `.dot` file must be fully commented (header, settings, clusters, nodes, edges, styles). Use the `graphviz-diagrams` skill for any Graphviz work.

## Work rules

- Company (CIH) rules, including the DBX connectivity status update, live in `~/Dropbox/CIH/CLAUDE.md` and skills in `~/Dropbox/CIH/.claude/skills/`, not in this file.
