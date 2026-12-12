---
name: closing-markets
description: List Polymarket markets that close soon, with live prices for each outcome. Read-only.
argument-hint: "[hours, default 24] [topic]"
---

List Polymarket markets that close soon. This command only reads. Don't place any order.

Arguments: $ARGUMENTS. A number is the window in hours (default 24). Any other words are a topic or search text.

1. Call `fere_polymarket_markets` with `feed: "closing"`, `hours` set to the window, and `limit: 10`. Pass a topic as `categories` when it is one of sports, politics, culture, tech, finance, geopolitics, weather, science or other, and as `text_query` otherwise.
2. Call `fere_polymarket_prices` with the `token_ids` of those markets (up to 20 per call). The feed's own prices can be an hour old.
3. Show a table, soonest first: market, end time, each outcome's live bid and ask, and the leading outcome.

If the discovery tool answers `research_access_required`, tell the user to request Agent Builder access at https://www.fereai.xyz/research.

Offer to place a bet, which follows the `fere-polymarket` and `fere-trade-safely` skills, but don't place one here.
