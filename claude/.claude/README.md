# ~/.claude (personal, global)

Claude Code settings that apply to every project on this machine. The files here come from the `claude` package in `~/dotfiles` (GNU Stow), so edit them in `~/dotfiles/claude/.claude/`, not through the links.

## What is here

| Path | What it is | Source |
| ---- | ---------- | ------ |
| `CLAUDE.md` | Personal rules loaded in every session: Google Drive safety, professional wording (proofread every document; `document-check` for full reviews), Markdown formatting check, Markdown for Google, facts and accuracy, text to paste elsewhere, engineering principles, skills and their docs (every skill has a README, kept in step with CLAUDE.md and READMEs), diagrams. | Link to dotfiles |
| `skills/` | Personal skills available everywhere (table below). | One link to `~/dotfiles/claude/.claude/skills/` |
| `README.md` | This file. | Link to dotfiles |
| `settings.json` | Machine settings. Not tracked in dotfiles. | Local |
| everything else | Claude Code's own state (history, projects, plugins, caches). Not tracked. | Local |

## Global skills

Each skill folder has its own `README.md`.

| Skill | What it does | Writes anywhere? |
| ----- | ------------ | ---------------- |
| [`gdrive-sync`](skills/gdrive-sync/README.md) | Push, pull or compare a local file with an existing Google Drive file, with conflict checks and backups. | Drive, only after you say yes |
| [`gdoc-markdown-compat`](skills/gdoc-markdown-compat/README.md) | Rules and lint checks for Markdown that must look right in Google Docs. | No |
| [`markdown-format-check`](skills/markdown-format-check/README.md) | Checks any Markdown file for formatting mistakes (unescaped `$`, broken bold, bad tables, headings, review spans, HTML left in Slack files). Run after every Markdown edit. | No (read-only) |
| [`doc-proofread`](skills/doc-proofread/README.md) | Proofreads every document created or edited for professional tone, spelling, grammar and punctuation, then re-reads the whole document for contradictions and conflicting wording, without changing facts. | Only the document being edited |
| [`document-check`](skills/document-check/README.md) | Full, interactive end-to-end review of a document: lists every contradiction, inconsistency, spelling, grammar and tone issue, asks one question at a time (re-checking after each answer what it affects), then applies all agreed changes in one pass and re-reads to confirm nothing is left. | Only the document being checked, with agreed changes |
| [`jira-reply-tracker`](skills/jira-reply-tracker/README.md) | Finds Jira tickets where someone is waiting on your reply. | No (read-only) |
| [`jira-create`](skills/jira-create/README.md) | Creates a Jira issue: asks for assignee, epic, description and acceptance criteria, writes the title, checks spelling and grammar, adds a cost estimate and a "costs approved before work starts" criterion when the work may cost money, shows the draft for approval. | Jira, only after you approve the draft |
| [`graphviz-diagrams`](skills/graphviz-diagrams/README.md) | Makes Graphviz diagrams as a fully commented `.dot` plus a `.png`. | `.dot` and `.png` files only |
| [`rex`](skills/rex/README.md) | Drives the Rex terminal app through its `rex` CLI: sessions, tabs, panes, running commands, reading output. Needs the `rex` CLI. | No files; Rex commands act on your terminal |

## Plugins (installed, not stowed)

Plugins are not part of the `claude` package. Claude Code keeps them in `~/.claude/plugins/` and records them in `settings.json`, and neither is tracked in dotfiles. Install them again on a new machine with the commands below.

### diagram-design

Third-party plugin ([`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design)) that makes diagrams as HTML or SVG and exports them to PNG or PDF. It adds the `diagram-design` skill and the commands `doctor`, `export-diagram`, `profile` and the `import-*` family (drawio, excalidraw, mermaid, plantuml).

**Needs**

- Claude Code with plugin support. Check: `claude --version`.
- Internet access to GitHub for the install.
- Python 3 with Playwright, for PNG and PDF export only. Check: `~/.venvs/diagram-design/bin/playwright --version`. Without it, `check` and SVG export still work.

**Install**

1. In Claude Code, add the marketplace and install the plugin:

   ```text
   /plugin marketplace add cathrynlavery/diagram-design
   /plugin install diagram-design@diagram-design
   ```

2. Optional, for PNG and PDF export:

   ```bash
   python3 -m venv ~/.venvs/diagram-design
   ~/.venvs/diagram-design/bin/pip install playwright
   ~/.venvs/diagram-design/bin/playwright install chromium
   ```

**Update:** `/plugin marketplace update diagram-design`, then `/plugin update diagram-design@diagram-design`.

**Writes anywhere?** Only the diagram files you ask for. Exports are written beside their source file.

This is separate from the `graphviz-diagrams` skill, which makes `.dot` and `.png` files. The rule that Graphviz diagrams are delivered as `.dot` and `.png` still applies to Graphviz work.

## Shared with GitHub Copilot CLI

The `copilot` package links `~/.copilot/copilot-instructions.md` to this `CLAUDE.md`, and Copilot's `settings.json` lists `~/.claude/skills` in `skillDirectories`. So Copilot uses the same rules and skills: write them so they make sense in both tools. See `~/.copilot/README.md`.

## Company-specific rules and skills

Nothing company-specific belongs in this directory. Company rules and skills are kept outside it, in the company's own folders.

## Adding a skill

Create `~/dotfiles/claude/.claude/skills/<name>/SKILL.md` and a `README.md`. Because `skills/` is one link, it appears at once; no restow needed. New files directly under `claude/.claude/` need `stow -R claude`.
