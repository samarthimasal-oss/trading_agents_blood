---
description: Compute Kelly position sizing with explicit risk-cap caveats
argument-hint: <win-rate> <payoff-ratio>
---

Ask for or read win rate `p` and payoff ratio `b` (average win / average loss). Run:

```bash
tradingagents quant kelly --win-rate <p> --payoff <b>
```

Interpret the fraction as a research starting point, not a live order size. Apply the project risk cap, lot step, min/max, freezing level, and funded gate before any sizing. Live trading remains disabled and funded size remains `0.00`. Do not touch trial1 data.
