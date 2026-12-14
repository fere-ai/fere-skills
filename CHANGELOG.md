# Changelog

## 1.0.0 (2026-12-14)

The plugin is now `fere-ai`, an MCP-only plugin for Claude Code, Claude, Cursor and Codex.

- Connects the Fere MCP server at `https://api.fereai.xyz/mcp`. You sign in with your Fere account through OAuth. No keys or secrets are stored.
- Seven skills: `fere-getting-started`, `fere-trade-safely`, `fere-signals`, `fere-momentum-buys`, `fere-perps`, `fere-polymarket` and `fere-earn`.
- Three read-only commands: `/fere-ai:portfolio`, `/fere-ai:closing-markets` and `/fere-ai:trending`.
- Cursor plugin and marketplace manifests, next to the Claude and Codex ones.
- Eval cases with mocked tools, including confirm-before-trade checks.
- Removed the local `fere.py` script, its tests and the old single `fere` skill.
- Added a security policy, contributing guide, code of conduct and issue templates.

## 0.1.0 (2026-09-23)

- First version: one `fere` skill with references for wallets, spot, Hyperliquid, Polymarket and Earn, backed by a local `fere.py` script.
- 2026-09-26: trimmed the references to rules an agent can act on.
