---
created: 2026-05-01
type: qa
tags: [obsidian, claude-code, quiz]
---

# Obsidian × Claude Code — Q&A and quiz

Two sections: short Q&A first (for quick lookup), then multiple-choice questions (for self-testing).

---

## Part 1 — Q&A

> [!question] What protocol do most Claude Code ↔ Obsidian integrations use?
> **Model Context Protocol (MCP).** It's the standard way Claude Code and Claude Desktop expose external tools and resources. Obsidian plugins like `obsidian-claude-code-mcp` run a local MCP server that the agent connects to.

> [!question] What's the difference between an "MCP integration" and an "embedded agent" style?
> **MCP**: Claude Code runs in your terminal; the Obsidian plugin exposes the vault to it over a local socket. **Embedded**: the agent UI lives *inside* Obsidian as a plugin pane. MCP is more flexible (any MCP client works); embedded is more seamless for non-terminal users.

> [!question] How does Claude "remember" things across sessions in this kind of setup?
> Through **session logs written into the vault**. There's no built-in long-term memory in Claude Code itself — continuity comes from the agent reading the last N session logs at the start of each run. This vault enforces that rule in [[CLAUDE.md]].

> [!question] Why does the [[CLAUDE.md]] rule require *two* notes per action (user note + index note)?
> Two audiences. The user-facing note is prose for a human reading the graph. The index note is a structured breadcrumb for the next Claude session — it lists files touched, decisions made, and links back. Without the index note, future Claude has to re-derive context from prose, which is lossy.

> [!question] Where do good starting examples live?
> [[research/obsidian-claude-code-integrations]] has the full list. The closest match for the workflow used here is [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain).

> [!question] Is the Obsidian Local REST API plugin still relevant?
> Yes, but mostly as a fallback. Newer integrations prefer MCP because it standardizes permissioning and works across clients (Claude Code, Claude Desktop, other MCP-compatible tools).

---

## Part 2 — Multiple-choice quiz

Pick one answer per question. Answers + explanations at the bottom.

> [!tip] Q1. What is the prime directive of this vault (per CLAUDE.md)?
> - **A.** Always run tests before committing
> - **B.** Every action produces a user-facing note *and* an index note for Claude
> - **C.** Never modify notes outside `notes/`
> - **D.** Use `[[wikilinks]]` for every word

> [!tip] Q2. Which protocol is the standard glue between Claude Code and Obsidian?
> - **A.** REST over HTTPS only
> - **B.** GraphQL
> - **C.** Model Context Protocol (MCP)
> - **D.** Server-Sent Events

> [!tip] Q3. What's the best place to look first when starting a new task in this vault?
> - **A.** The web
> - **B.** GitHub trending
> - **C.** Existing notes in the vault, then `_claude/sessions/` for recent context
> - **D.** Stack Overflow

> [!tip] Q4. Which repo is the closest match to the workflow this vault adopts?
> - **A.** `MarkusPfundstein/mcp-obsidian`
> - **B.** `eugeniughelbur/obsidian-second-brain`
> - **C.** `Roasbeef/obsidian-claude-code`
> - **D.** `ZorroCheng-MC/obsidian-vault-manager-plugin`

> [!tip] Q5. What lives in `_claude/sessions/`?
> - **A.** Encrypted secrets
> - **B.** Date-stamped session logs that the next Claude session reads to stay coherent
> - **C.** A backup of the vault
> - **D.** Plugin configuration

> [!tip] Q6. Which is **not** a recurring pattern across the second-brain articles?
> - **A.** Persistent memory via session logs
> - **B.** Vault-first research (search the vault before the web)
> - **C.** Daily inbox triggers
> - **D.** Auto-publishing notes to a public website

---

### Answer key

> [!success]- Click to reveal answers
> 1. **B** — see [[CLAUDE.md]]. The two-note rule is the core invariant.
> 2. **C** — MCP. REST is the older fallback path.
> 3. **C** — vault-first research is the recurring pattern in every second-brain write-up.
> 4. **B** — `obsidian-second-brain` ships a Claude Code skill, vault-first research, and scheduled agents.
> 5. **B** — session logs. They're the memory mechanism.
> 6. **D** — auto-publishing isn't part of the pattern; the other three are.

---

## Open questions (no answers yet — research targets)

- What's the right cadence for archiving old session logs without losing breadcrumbs?
- Does any MCP integration support multi-vault routing from one Claude Code instance?
- How do spaced-repetition plugins (e.g. Obsidian Spaced Repetition) interoperate with quiz notes like this one?

→ Tracked in [[_claude/index/2026-05-01-vault-bootstrap]].
