---
name: quant-math
description: Use Blood-native quant formulas and the agent math spec for research. Never claims guaranteed profit, never enables live/funded trading, never touches trial1 data.
---

# Quant math research (Blood)

Use the Blood CLI for arithmetic so numbers come from tested functions, not model guessing:

- `tradingagents quant kelly --win-rate <p> --payoff <b>`
- `tradingagents quant report --path <returns.csv>` (CSV column 1 = simple returns)
- For validation/CI/walk-forward, use `ta_research` (packages/research) with synthetic fixtures only.

## Rules

- State conventions: simple returns, annualization (252 default), costs, and fill timing.
- Report sample size, mean, CI, profit factor, max drawdown, and multiple-testing caveat.
- A backtest is evidence, not proof. Never claim "makes money in any market."
- Live trading is disabled; funded size stays `0.00`; funded live requires a registered passing trial with matching Blood code digest.
- Never open `trial1` bars/signals/trades/PnL before `2027-01-27 23:59:00 UTC`.
- If data is missing/corrupt, fail closed and say so.
