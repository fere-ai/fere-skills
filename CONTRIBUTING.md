# Contributing

Thanks for helping improve the Fere AI plugin. This repo holds the plugin manifests, agent skills, commands and evals. The tools themselves live on the Fere MCP server at `https://api.fereai.xyz/mcp`.

## Layout

| Path | What it is |
|---|---|
| `skills/<name>/SKILL.md` | One agent skill. Frontmatter has `name` and `description`. |
| `commands/<name>.md` | A slash command, run as `/fere-ai:<name>`. Commands only read and never trade. |
| `evals/<case>/prompt.md` | One test request, with `description`, `max_turns` and `allowed_tools` in the frontmatter. |
| `evals/<case>/graders/*.md` | PASS and FAIL rules for that case. |
| `evals/mocks/fere-ai/` | Canned answers for each `fere_*` tool, so evals run without a live account. |
| `.claude-plugin/` | Claude Code plugin and marketplace manifests. |
| `.cursor-plugin/` | Cursor plugin and marketplace manifests. |
| `.codex-plugin/`, `.agents/` | Codex manifests. |
| `.mcp.json`, `mcp.json` | The MCP server connection for Claude and for Cursor. |

## Writing a skill

- Start the `description` with "Use when" and name the requests it covers. The agent picks skills by their description, so a vague one never gets used.
- Any step that moves money follows `fere-trade-safely`: confirm the amount, asset, chain and any leverage with the user, wait for a clear yes, check the balance, and use a new idempotency key.
- Never let the agent guess a contract address. It takes one from a Fere tool or from the user.
- Keep rules short and actionable. Put the reason next to a rule when the rule alone could be misread.

## Evals

Every skill that can trade needs an eval case with a grader that fails if a write runs before the user says yes. The write tools' mocks in `evals/mocks/fere-ai/` already flag this: a write that runs before confirmation returns an error the graders catch.

To add a case:

1. Create `evals/<case>/prompt.md` with the request as a user would type it.
2. Add one grader per behaviour in `evals/<case>/graders/`, each with a clear PASS and FAIL line.
3. Add a mock for any new tool the case calls.

Results go in `evals/results/`, which git ignores.

## Versions and changelog

Bump the version in every manifest together: `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json`, `.codex-plugin/plugin.json`, `plugin.json` and `.agents/plugins/marketplace.json`. Add an entry to [CHANGELOG.md](CHANGELOG.md).

## Pull requests

- One change per pull request, with a line on why.
- Run the evals your change touches and say what passed.
- Don't commit keys, wallet addresses or real account data.

## Issues and security

Use the issue templates for bugs and ideas. Report security problems privately as described in [SECURITY.md](SECURITY.md), not in a public issue.

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
