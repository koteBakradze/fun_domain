# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this vault is

This is an **Obsidian vault** (`fun_domain`) — not a code repository. The primary medium of work here is markdown notes. Obsidian is the user's primary communication channel; the terminal is secondary.

## The Prime Directive: write notes for everything

**Every action you take MUST produce at least two notes:**

1. **A user-facing note** — written for the human. Lives under `notes/` (or a topical folder). Plain prose, links to sources, conclusions stated up front. This is what the user reads in Obsidian.
2. **An index note for Claude** — written for future Claude sessions. Lives under `_claude/index/`. Captures what was done, why, what files were touched, and pointers to the user-facing note. This is the breadcrumb trail future-you reads to stay coherent.

If you do work and don't leave these two notes, the work is not done. No exceptions — even small lookups, decisions, or course corrections get a note.

### Note conventions

- Use `[[wikilinks]]` between notes — that's how Obsidian's graph view works. Always link the index note to its user-facing note and vice versa.
- Front-matter on every note:
  ```yaml
  ---
  created: YYYY-MM-DD
  type: research | qa | decision | session-log | index
  tags: [topic1, topic2]
  ---
  ```
- File names: `kebab-case.md`. Dates in ISO format.
- Session logs go in `_claude/sessions/YYYY-MM-DD-<slug>.md`. Read the most recent two before starting new work — that's how memory carries across sessions.
- The vault root has `MAP.md` — the human-curated entry point. Update it when adding a major topic area.

### Folder layout (create as needed)

```
notes/              # user-facing notes, organized by topic
_claude/
  index/            # one index note per piece of work
  sessions/         # session logs (date-stamped)
research/           # link collections, source dumps
qa/                 # Q&A notes and quizzes
```

## Working style

- Default to writing rather than explaining in chat. If the user asks a question, the answer should land in a note; the chat reply points to that note.
- Cite sources inline as markdown links. When research includes GitHub repos, include the full URL — links inside Obsidian must work when clicked.
- For multi-answer / quiz-style notes, use Obsidian callouts (`> [!question]`, `> [!tip]`) so they render distinctly.
- Never silently overwrite a user note. If a note exists, append a dated section or create a new note that links to the old one.

## Starter notes (already created)

- `MAP.md` — vault map
- `research/obsidian-claude-code-integrations.md` — repos and articles
- `qa/obsidian-claude-qa.md` — Q&A and multiple-choice questions
- `_claude/index/2026-05-01-vault-bootstrap.md` — index note for this bootstrap session
- `_claude/sessions/2026-05-01-bootstrap.md` — session log
