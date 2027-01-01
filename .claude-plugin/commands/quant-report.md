---
description: Compute a quant report from a returns CSV using Blood-native formulas
argument-hint: <returns.csv>
---

Run:

```bash
tradingagents quant report --path <returns.csv>
```

Then explain: Sharpe (252 annualization), max drawdown, profit factor, and expectancy; include trade/return count and state that this is statistical evidence, not a guarantee. If the CSV has a header, note that only the first column is used. Do not change live/funded settings or touch trial1 data.
