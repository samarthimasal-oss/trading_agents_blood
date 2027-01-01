---
description: Kelly sizing research with risk-cap caveats
---

Run `tradingagents quant kelly --win-rate <p> --payoff <b>`. Treat the result as a research starting point; apply risk caps, lot step/min/max, freezing level, and funded gate before any sizing. Live stays disabled; funded size stays `0.00`; no trial1 access.
