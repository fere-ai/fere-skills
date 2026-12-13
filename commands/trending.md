---
name: trending
description: Show trending tokens on a chain, with price, volume and liquidity. Read-only.
argument-hint: "[chain] [min 24h volume in USD]"
---

Show trending tokens. This command only reads. Don't buy anything.

Arguments: $ARGUMENTS. A chain name (base, solana, ethereum, arbitrum and so on) narrows it to that chain; omit it for all chains. A dollar figure such as `10M` or `500k` is the minimum 24h volume.

1. Call `fere_trending_tokens` with `chain`, `min_volume_24h_usd` (convert `10M` to 10000000) and `limit: 10`.
2. Show a table in the returned order: rank, symbol, chain, contract address, price, 24h volume, liquidity and 24h change.

If the tool answers `research_access_required`, tell the user to request Agent Builder access at https://www.fereai.xyz/research.

Offer to check signals on any of them (`fere-signals`) or to buy (`fere-momentum-buys`), but don't do either here.
