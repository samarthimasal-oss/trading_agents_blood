---
description: Review a backtest for look-ahead, costs, drawdown, and multiple-testing risks
argument-hint: <returns.csv or research summary>
---

Use the agent math spec (`docs/plans/agent-math-spec.md`) and the quant skill. Check:

- information set/causality and no forming-bar/look-ahead leakage;
- costs, slippage, fill timing, and next-bar execution;
- sample size, expectancy CI, profit factor, max drawdown;
- multiple-testing/deflated-Sharpe adjustment and walk-forward folds;
- any claim of positive edge is conditional and not guaranteed.

Run `tradingagents quant report --path <returns.csv>` when available. Fail closed on missing/corrupt data. Never enable live/funded trading or open trial1 data.
