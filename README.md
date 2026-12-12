# Fere AI plugin

Trade crypto from Claude and Cursor with your [Fere AI](https://www.fereai.xyz/) account.

The plugin connects the Fere MCP server (`https://api.fereai.xyz/mcp`) and adds skills that teach the agent how to use it safely. It can:

- make gasless swaps and bridges on Ethereum, Base, Arbitrum, BNB, Polygon, Robinhood Chain and Solana
- find trending tokens and read technical signals
- trade Hyperliquid perps and spot
- bet on Polymarket
- earn yield on USDC

Trades execute on-chain from your own Fere wallets. The agent confirms the amount, asset and chain with you before every trade.

## Install

### Claude Code

```
/plugin marketplace add fere-ai/fere-skills
/plugin install fere-ai@fere-skills
```

The first time a Fere tool runs, Claude asks you to sign in to Fere in your browser.

### Claude (claude.ai and desktop)

Download this repository as a zip and upload it as a plugin in Claude's settings. To add the tools without the skills, add a custom connector with the URL `https://api.fereai.xyz/mcp`.

### Cursor

Install **Fere AI** from the Cursor Marketplace once it's listed. `mcp.json` registers the same server.

### Codex

Codex reads `.codex-plugin/plugin.json`, which points at `./skills/`. Add the MCP server `https://api.fereai.xyz/mcp` in Codex's MCP settings.

### Upgrading from `fere-skills`

The plugin was called `fere-skills`. It's now `fere-ai`, an MCP-only plugin with no local scripts or keys. Remove the old one and install the new one:

```
/plugin uninstall fere-skills@fere-skills
/plugin install fere-ai@fere-skills
```

## Use

Ask in plain words, for example:

- "Find prediction markets ending in the next 2 hours and buy the winning side for $5"
- "Check RSI on ETH and open a 2x short with a 5% stop-loss and 10% take-profit if it shows signs of a correction"
- "Find trending coins on Base with over $10M volume and buy $50 of the top 2"

| Skill | Use |
|---|---|
| `fere-getting-started` | Wallets, funding, credits, access errors |
| `fere-trade-safely` | Confirming, retrying and checking every trade |
| `fere-signals` | RSI, MACD and other indicators |
| `fere-momentum-buys` | Trending tokens, and buying the top few |
| `fere-perps` | Leveraged longs and shorts, Hyperliquid spot |
| `fere-polymarket` | Prediction markets |
| `fere-earn` | Yield on USDC |

Three commands only read and never trade:

| Command | Shows |
|---|---|
| `/fere-ai:portfolio` | Wallets, holdings, perp, Polymarket and Earn positions |
| `/fere-ai:closing-markets [hours] [topic]` | Polymarket markets closing soon, with live prices |
| `/fere-ai:trending [chain] [min volume]` | Trending tokens |

Trending tokens, technical signals and Polymarket discovery need Agent Builder access. Request it at https://www.fereai.xyz/research.

## Data and permissions

- The plugin talks only to `api.fereai.xyz`. It sends the tool calls the agent makes: trade instructions (tokens, amounts, chains, prices) and account reads.
- You sign in with your Fere account through OAuth in your browser. The plugin holds no keys or secrets.
- Trades move real money from your Fere wallets and can't be reversed.
- See Fere's [Terms](https://docs.fereai.xyz/legal/terms) and [Privacy Policy](https://docs.fereai.xyz/legal/privacy).

## Docs

- MCP setup and tool reference: https://docs.fereai.xyz/mcp
- Issues: https://github.com/fere-ai/fere-skills/issues

## License

MIT. See [LICENSE](LICENSE).
