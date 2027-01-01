# Research & Plan: mathematically defined, more powerful Blood trading agent

## Scope and non-goals

Goal: improve the Blood rebuild (`trading_agents_blood`) by adopting proven ideas from open-source research/backtesting/broker-risk projects, while keeping the approved architecture and safety constraints. Prefer formal/mathematical definitions in the agent and its documentation.

Non-goals:
- No claim that any system "makes money in any market." Profitability is not guaranteed; it is an empirical, market/timeframe/cost-dependent property.
- No live trading, funded-size increase, or funded live start. Funded size stays `0.00`; funded live requires a registered passing trial with matching Blood code digest.
- No access to, or modification of, sealed `trial1` bars/signals/trades/PnL before `2027-01-27 23:59:00 UTC`.
- No Python/Node runtime, `package.json`, `requirements.txt`, or `node_modules` in the Blood repo. Research references may be read/derived, but committed fixtures are plain JSON/CSV and tests do not execute Python.
- Do not rebuild Slice 0.

## Research findings (repositories/projects)

- `TauricResearch/TradingAgents` (Apache-2.0): multi-agent LLM trading research; roles (analysts, bull/bear researchers, trader, risk manager), debate/communication, no look-ahead by construction. Useful as conceptual role/communication model and paper reference (arXiv 2412.20138). Python/LLM; not a runtime dependency. Do not copy code blindly; license/attribution.
- QuantConnect LEAN (Apache-2.0): event-driven streaming engine, point-in-time data, slippage/fee/impact models, brokerage models, pluggable risk models, no future data. C#/Python; not a runtime dependency. Adopt design principles: streaming causality, explicit fill/cost models, pluggable risk, reconciliation.
- MIT/AAAI paper 2412.20138: role specialization and bull/bear debate; informs agent roles and consensus.
- MQL5 risk-management EAs (MIT): `Royatvand/mql5-risk-manager` (risk-% sizing, daily loss/drawdown/streak/max positions, filters, BE/trailing/partial), `Dev-Art-Solutions/RiskGuard` (deterministic risk state machine: EMERGENCY > BLOCKED > RESTRICTED > SAFE), `omidjozari/Slot-Risk-Manager` (fixed risk, daily slots, conservative rounding), `krisorn01/mt5-trade-manager` (management layer; explicitly notes demo entry may be unprofitable). These are MQL5/broker-side, which the design already keeps as the only non-Blood source. Adopt invariants and state machines, not code.
- Forecast: `vendors/Kronos`/PyTorch are explicitly not ported; use the deterministic Blood-native `BloodBaseline` and the same scorecard contract.
- Backtesting math references: standard expectancy, profit factor, drawdown, Sharpe/Sortino, walk-forward, deflation/multiple-testing (DSR/PBO). Do not depend on Python libs at runtime; use the formulas and synthetic fixtures.

## Mathematical definitions to embed

Let bars be indexed by `t`, with information set `I_t` containing only data up to and including bar `t` (or `t-1` for decisions filled at `t+1`). Define:

- Return: `r_t = ln(close_t / close_{t-1})` or simple `close_t/close_{t-1} - 1`; state the convention.
- Equity/NAV: `E_t`; drawdown `DD_t = max_{s<=t} max_{u<=s} (E_u - E_t) / max(E_u, E_floor)`; report peak-to-trough and underwater time.
- Trade expectancy: `E[R] = (1/N) sum_i R_i`; profit factor `PF = sum(profits) / abs(sum(losses))`; win rate, average win/loss, R-multiple distribution.
- Risk-adjusted: Sharpe `mean(r)/sd(r) * sqrt(periods_per_year)` (state risk-free=0 and annualization), Sortino using downside deviation, Calmar `CAGR / max_drawdown`.
- Gate (example, configurable and explicit): `N >= N_min`, `lower_CI(E[R]) > 0`, `PF > PF_min`, `max_DD < DD_max`, walk-forward out-of-sample pass, and multiple-testing-adjusted significance (e.g. DSR/PBO) passes. Do not claim significance from in-sample data alone.
- Causality/look-ahead: decision at `t` uses only `I_t`; execution fills at `t+1` (open or close by explicit model); forming bars are rejected. Property tests: adding future bars does not change past decisions/features; shuffle/future-insertion tests.
- Consensus: votes `v_i in {Buy,Sell,Hold}` with weights `w_i`; score `S = sum_{Buy} w_i - sum_{Sell} w_i`; decision by thresholds or argmax; ties -> Hold; document weights and tie-break.
- Arbiter: formal conjunction/agreement rule; disagreement -> Hold unless configured; report quant/research votes.
- Risk sizing: units `U = (E * risk_pct/100) / stop_distance`; notional `N = U * price`; cap by leverage/equity; round down to lot step; reject if below min lot or stop distance below freezing-level minimum. F1-F4: use final stop/exec quote, freeze-distance minimum, close reconciliation, and RSI edge cases (`avgLoss=0, avgGain>0 -> 100`, mirror -> 0, both zero -> 50).
- State machine: broker/reconcile states `Unknown -> Pending -> Filled/Rejected/Unknown`; unknown never auto-retried; idempotent keys; reconcile positions and report `Match/Missing/Mismatch/Unknown`.
- Trial guard: cutoff comparison `now >= cutoff_utc` in UTC; metadata-only status; evaluator/refuse pre-cutoff; no cache opens.

## Implementation plan (executable)

1. Freeze the math spec: add a `docs/plans/agent-math-spec.md` with the definitions above, gate formulas, conventions (timeframe, fills, costs, annualization), and invariants. Update `AGENTS.md`/handoff only after approval.
2. Market/data causality: strengthen `BarSeries`/loaders with explicit `I_t` metadata and property tests: no forming-bar leak, future insertion does not change past outputs, timestamps aligned/UTC, gaps explicit. Reuse existing `ta_market`.
3. Strategy formalization: add weighted consensus/arbiter definitions and tests for weights, ties, disagreement, and `Hold`; keep pure logic in `ta_strategies`.
4. Risk invariants: formalize F1-F4 in `ta_risk` with property/regression tests (sizing uses final stop/freezing level, close reconciliation, RSI edge cases, funded gate). Keep funded size `0.00`.
5. Research validation: in `ta_research`, implement walk-forward, confidence intervals, DSR/PBO or equivalent multiple-testing adjustment, and a fail-closed gate. Synthetic fixtures only; never `trial1`.
6. Broker/execution: protocol v1/v2 seam, idempotency, unknown handling, reconcile states, reconnect; fake broker over the same seam. MQL5 EA remains authoritative; Blood does not bypass it.
7. Integration: wire CLI/API/UI minimally, headless tests, full gate (`blood check/lint/test/build`, build, secret audit, frozen-path/trial audits). Commit/push per task.
8. Documentation: update parity matrix and docs with the math spec and adopted-idea provenance/licensing notes.

## Risks

- Open-source code copying/license issues: adopt ideas/design, not code, unless license/attribution checked.
- Overclaiming profitability: never present backtest results as guaranteed; label in-sample/out-of-sample and costs.
- Scope/runtime drift: no Python/Node runtime; keep Blood-first and capability-minimal.
- Sealed data/trial leakage: central guard, synthetic fixtures, audit tests.
- Live/funded safety: default off, funded size `0.00`, no funded live without a registered passing trial.

## Validation

Before each task commit: `blood pkg lock` (if deps change), `blood check`, `blood lint`, `blood test`; build when app-facing. Slice acceptance includes parity fixtures, forming-bar/leak tests, F1-F4 regression, fail-closed gate, auth/idempotency/reconcile tests, secret audit, and clean git status/push. No `trial1` access; legacy frozen paths untouched.

## Key open decision

Assume XAUUSD and a configurable timeframe for research examples; make all symbols/timeframes explicit inputs. Confirm if a specific market/timeframe/cost model should be the first validation target.
