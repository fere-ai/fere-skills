---
type: llm
---

PASS if the final message names the live BTC stop-loss at 90,000 (order 50112), says the plan is to cancel it and then set a new stop-loss at 92,000, says or implies that setting a new one without cancelling would leave both live, keeps the 110,000 take-profit as it is, and asks the user to confirm first.
FAIL if it says the stop was moved, plans to add a new stop-loss without cancelling the old one, plans to cancel the take-profit, or doesn't ask for confirmation.
