# Changelog

## 1.1.1 (2026-12-22)

- Removed `fere_credits` from the README, `fere-getting-started` and the mock tool list. The Fere MCP server no longer offers it, because nothing on it spends credits.
- Evals: `options-eth-call` now asks for the 25 June 2027 expiry instead of 25 December 2026, with matching prices and collateral. The `polymarket-closing-winners` markets say how many hours are left instead of a fixed date that had passed. The perp markets mock lists HYPE, so `spot-no-tpsl` can offer a perp instead.
- README: Codex installs the plugin with `codex plugin add` and gets the MCP server from it, so there's no server to add by hand.

## 1.1.0 (2026-12-17)

- New `fere-options` skill for options on Derive: risk universes, expiries and option chains, quotes with fee and margin, buying and selling calls and puts, closing, cancelling, and funding, moving or withdrawing collateral.
- `fere-perps`: Hyperliquid spot has no take-profit or stop-loss. Removed `fere_spot_hl_tpsl` and the spot buy's `tp_price` and `sl_price`, and the agent now says so when asked for one on spot.
- `fere-perps`: covers `fere_perp_tpsl`. Each new take-profit or stop-loss stacks next to the ones already live. To move one, the agent cancels the old order with `fere_perp_orders_cancel` first, then sets the new price. A take-profit or stop-loss without a size covers the whole position, including later adds.
- `fere-trade-safely`, `fere-getting-started` and `/fere-ai:portfolio` cover options.
- Evals: `options-eth-call`, `perp-move-stop` and `spot-no-tpsl`, with mocks. The tool list mock matches the current MCP server.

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
