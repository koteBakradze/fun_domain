---
created: 2026-05-01
type: research
tags: [obsidian, claude-code, mcp, second-brain]
---

# Obsidian × Claude Code — integrations & resources

A research starting point. The ecosystem around using Obsidian as an AI "second brain" with Claude Code is active — most integrations route through the **Model Context Protocol (MCP)**, which lets Claude Code read and write your vault as if it were a working directory.

## GitHub repos worth exploring

### MCP-based integrations (Claude Code ↔ Obsidian)

- [iansinnott/obsidian-claude-code-mcp](https://github.com/iansinnott/obsidian-claude-code-mcp) — Obsidian plugin that runs an MCP server (default port 22360); Claude Code auto-discovers vaults over WebSocket.
- [jacksteamdev/obsidian-mcp-tools](https://github.com/jacksteamdev/obsidian-mcp-tools) — semantic search + custom Templater prompts exposed via MCP. Works with Claude Desktop and any MCP client.
- [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) — MCP server that talks to Obsidian via the Local REST API community plugin. List files, read, search.
- [mohemohe/obsidian-claude-code-integration](https://github.com/mohemohe/obsidian-claude-code-integration) — local MCP server with permission gating for file access.

### Embedded-agent style (Claude *inside* Obsidian)

- [YishenTu/claudian](https://github.com/YishenTu/claudian) — embeds Claude Code as a collaborator; vault becomes the agent's CWD with read/write/search/bash.
- [Roasbeef/obsidian-claude-code](https://github.com/Roasbeef/obsidian-claude-code) — native Obsidian plugin embedding Claude as an in-vault assistant.

### Skill / workflow packs

- [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) — Claude Code **skill** for Obsidian. 31 commands, vault-first research, scheduled agents. Closest to the workflow this vault aims for.
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) — wiki-vault pattern based on Karpathy's LLM Wiki. `/wiki`, `/save`, `/autoresearch` commands.
- [ZorroCheng-MC/obsidian-vault-manager-plugin](https://github.com/ZorroCheng-MC/obsidian-vault-manager-plugin) — Claude plugin marketplace integration.

## Articles & write-ups

- [How to Build an AI Second Brain with Claude Code and Obsidian — MindStudio](https://www.mindstudio.ai/blog/build-ai-second-brain-claude-code-obsidian)
- [From Notes to Knowledge: The Claude and Obsidian Second-Brain Setup — Towards AI](https://pub.towardsai.net/from-notes-to-knowledge-the-claude-and-obsidian-second-brain-setup-37af4f47486f)
- [How to Build Your AI Second Brain Using Obsidian + Claude Code — Noah's Substack](https://noahvnct.substack.com/p/how-to-build-your-ai-second-brain)
- [I Built an AI-Powered Second Brain with Obsidian + Claude Code — Sonny Huynh / Medium](https://sonnyhuynhb.medium.com/i-built-an-ai-powered-second-brain-with-obsidian-claude-code-heres-how-b70e28100099)
- [Obsidian + Claude Code as a second brain — DEV Community](https://dev.to/joao_victorsouza_ef8ff8a/obsidian-claude-code-as-a-second-brain-1n71)
- [How I Took Karpathy's LLM Wiki and Built an AI-Powered Second Brain in Obsidian — AI Maker](https://aimaker.substack.com/p/llm-wiki-obsidian-knowledge-base-andrej-karphaty)
- [Claude Code + Obsidian: Build an AI Second Brain That Actually Works — Code With Seb](https://www.codewithseb.com/blog/claude-code-obsidian-second-brain-guide)
- [Claude Code + Obsidian: Build a Second Brain That Actually Thinks — DEV](https://dev.to/mibii/claude-code-obsidian-build-a-second-brain-that-actually-thinks-d61)
- [Second Brain Setup in Obsidian with Claude (Karpathy's Method) — Dreams AI Can Buy](https://dreamsaicanbuy.com/learn/second-brain-setup)

## Forum / official

- [Claude MCP for Obsidian using REST API — Obsidian Forum thread](https://forum.obsidian.md/t/claude-mcp-for-obsidian-using-rest-api/93284)

## Patterns that recur across all of these

1. **Persistent memory via session logs** — every session writes a dated log into the vault; the next session reads the last few logs to stay coherent. This vault adopts the same rule (see [[CLAUDE.md]]).
2. **Vault-first research** — Claude searches the vault *before* the web. Existing notes are the source of truth.
3. **Daily inbox triggers** — a recurring time (morning coffee, end of lunch) where Claude processes the inbox folder and surfaces cross-note connections.
4. **MCP over Local REST API** — most mature integrations use MCP; the older REST API plugin path still works but is being eclipsed.

## Open questions for follow-up research

- Which MCP integration plays best with Obsidian Sync / multi-device?
- Can scheduled agents (cron-style) write into the vault while Obsidian is closed?
- Best practice for embedding evals/quizzes inside notes (Anki-compatible? Spaced-repetition plugins?)

→ See [[qa/obsidian-claude-qa|Q&A]] for working answers and a quiz.
→ Tracked in [[_claude/index/2026-05-01-vault-bootstrap|bootstrap index]].
