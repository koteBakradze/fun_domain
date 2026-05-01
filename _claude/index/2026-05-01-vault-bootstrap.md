---
created: 2026-05-01
type: index
tags: [bootstrap, claude-index]
links_to:
  - CLAUDE.md
  - MAP.md
  - research/obsidian-claude-code-integrations.md
  - qa/obsidian-claude-qa.md
---

# Index: vault bootstrap (2026-05-01)

**Audience:** future Claude sessions. Read this before doing any new work in `fun_domain`.

## What happened

User asked Claude to bootstrap a fresh Obsidian vault (`fun_domain`) into a working knowledge base for Obsidian + Claude Code workflows. The vault was empty (only the default `Welcome.md`).

## What was created

| Path | Purpose |
|---|---|
| `CLAUDE.md` | Operating rules. **The prime directive: every action → user note + index note.** |
| `MAP.md` | Human-facing entry point. Updated when new topic areas are added. |
| `research/obsidian-claude-code-integrations.md` | Curated list of GitHub repos, articles, forums on Obsidian × Claude Code. |
| `qa/obsidian-claude-qa.md` | Q&A + 6-question multiple-choice quiz with answer key. |
| `_claude/index/2026-05-01-vault-bootstrap.md` | This file. |
| `_claude/sessions/2026-05-01-bootstrap.md` | Session log for this bootstrap. |

## Decisions worth remembering

- **Folder layout** chosen: `notes/`, `research/`, `qa/`, `_claude/index/`, `_claude/sessions/`. The `_claude/` prefix keeps machine-facing material visually separated from user notes in the Obsidian file tree.
- **Front-matter is mandatory** on every note (`created`, `type`, `tags`). Use ISO dates.
- **Wikilinks over markdown links** when pointing within the vault — needed for Obsidian's graph view.
- **Sources cited inline** with full URLs — they must remain clickable from inside Obsidian.

## Open threads (pick these up next session)

1. Decide whether to install one of the MCP plugins from [[research/obsidian-claude-code-integrations]] — `iansinnott/obsidian-claude-code-mcp` is the leading candidate.
2. Establish a daily-inbox trigger workflow (the pattern most articles converge on).
3. Answer the open questions logged at the bottom of [[qa/obsidian-claude-qa]].
4. Decide if quiz notes should integrate with a spaced-repetition plugin.

## Cross-links

- ← [[MAP.md]]
- → [[research/obsidian-claude-code-integrations]]
- → [[qa/obsidian-claude-qa]]
- → [[_claude/sessions/2026-05-01-bootstrap]]
