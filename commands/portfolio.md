---
name: portfolio
description: Show the user's Fere portfolio across wallets, perps, options, Polymarket and Earn. Read-only.
---

Show the user's Fere portfolio. This command only reads. Don't place, change or cancel anything.

1. Call `fere_wallets` and `fere_holdings`.
2. Call `fere_perp_orders`, `fere_options_account`, `fere_options_positions`, `fere_polymarket_account` and `fere_earn_positions`. Skip any that errors and say which part is missing.
3. Reply with:
   - the EVM and Solana addresses
   - a table of token holdings over $1: chain, token, amount and USD value, largest first
   - open perp positions and orders with their take-profit and stop-loss, if any
   - options collateral per universe and open option positions, if any
   - Polymarket cash, open positions and open orders, if any
   - Earn positions with current value, if any
   - the total USD value
4. Note that `fere_holdings` can lag a recent deposit or trade.

End with up to three short next steps the user could take. Don't act on them.
