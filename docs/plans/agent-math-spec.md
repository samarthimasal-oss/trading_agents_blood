# Agent math spec (Slice 2/3 formalization)

This document freezes the mathematical conventions used by the Blood agent
formalization. Implementations must match these definitions; tests compare to
explicit formulas and tolerances.

## 1. Time, information, and causality

- Bars are indexed `t = 0, 1, ...`; each bar has `ts_utc` aligned to
  `timeframe_seconds(Timeframe)`.
- Information set `I_t` contains only bars with `ts_utc <= t`.
- A decision computed at `t` uses only `I_t`. Execution fills at `t+1` using the
  explicit fill model (open or close, documented per strategy).
- Forming bars are rejected (`ts_utc >= now_ts`).
- Gaps are explicit: missing bars are not imputed unless a loader documents
  forward-fill (not used by default).
- Look-ahead property: inserting bars after `t` does not change any feature,
  vote, size, or replay result computed from bars `<= t`.

## 2. Returns, equity, and risk

- Simple return `r_t = close_t / close_{t-1} - 1`.
- Log return `logr_t = ln(close_t / close_{t-1})`.
- Equity/NAV `E_t`; starting equity `E_0`.
- Drawdown `DD_t = max_{s <= t} (max_{u <= s} E_u - E_t) / max(E_u, E_floor)`.
  Report peak-to-trough `max_DD` and underwater time.
- Trade return `R_i` in R-multiples; expectancy `E[R] = (1/N) sum R_i`.
- Profit factor `PF = sum(profits) / abs(sum(losses))` (0 if no losses).
- Win rate `W/N`; average win `A_w`; average loss `A_l`.
- Sharpe (annualized, risk-free 0): `mean(r) / sd(r) * sqrt(periods_per_year)`.
- Sortino: replace `sd` with downside deviation below a target (default 0).
- Calmar: `CAGR / max_DD` (guard `max_DD == 0`).

## 3. Consensus and arbiter

- Vote `v_i in {Buy, Sell, Hold}` with weight `w_i > 0`.
- Score `S = sum_{Buy} w_i - sum_{Sell} w_i`.
- Decision: Buy if `S > 0`; Sell if `S < 0`; Hold if `S == 0` (tie).
  Optionally require a minimum weight margin; default is exact tie -> Hold.
- Unweighted tally uses `w_i = 1` and majority, with tie -> Hold.
- Arbiter: if either side is Hold -> Hold; if quant == research -> that vote;
  otherwise Hold (configurable disagreement policy; default Hold).

## 4. Sizing and F1-F4 fixes

- Risk per trade `risk_amount = E * risk_pct / 100`.
- Units `U = risk_amount / stop_distance`; notional `N = U * price`.
- Cap by configured max notional/leverage; round down to lot step/min/max.
- Reject if `E <= 0`, `price <= 0`, `stop_distance <= 0`, or notional below
  minimum executable size.
- Freezing/minimum distance: `d_min = min_distance + freezing_level`; if
  `|entry - stop| < d_min`, use `d_min` for sizing and reject/resize when the
  stop is not movable.
- F1: size from the actual execution quote/final stop; reject or resize if the
  stop distance changes materially (default threshold 20% reduction).
- F2: use one broker minimum-distance definition including `freezing_level`.
- F3: close preparation marks processed only after the position is confirmed
  gone (`position_gone == true`); otherwise reconcile.
- F4: RSI with Wilder smoothing:
  `rs = avg_gain / avg_loss`; `RSI = 100 - 100/(1+rs)`.
  Edge cases: `avg_loss == 0 && avg_gain > 0 -> 100`; mirror -> 0;
  both zero -> 50.

## 5. Validation and multiple testing

- Trade list `R_1..R_N` (R-multiples), `N >= N_min`.
- Mean `mu`, sample sd `s`, standard error `se = s / sqrt(N)`.
- Confidence interval `mu +/- z * se` (95% default, z=1.96).
- t-statistic `t = mu / se`.
- Multiple-testing adjustment: with `m` trials, use a Bonferroni critical
  value `z_adj(m)` from a documented table/approximation (e.g. 2.807 for
  m<=10, 3.29 for m<=20, 3.89 for m<=50, 4.42 for m<=100). The gate requires
  `t > z_adj(m)` for the primary expectancy claim.
- Profit factor `PF`, max drawdown `DD_max`, and per-fold out-of-sample
  expectancy must also meet configured thresholds.
- Walk-forward: split into contiguous folds; each out-of-sample fold must have
  positive expectancy (or meet configured threshold); aggregate gate applies.
- Fail closed: missing/NaN/Inf, `N < N_min`, or missing data -> reject.

## 6. Broker/execution states

- Intent has a unique idempotent key. Duplicate key returns the original
  result without a new order.
- States: `Pending -> Filled | Rejected | Unknown`. Unknown is never
  automatically retried; it requires reconcile/reconcile result.
- Reconcile: `Match` when quantities equal; `Missing` when expected non-zero
  and broker zero; `Mismatch` otherwise; `Unknown` for invalid/negative data.
- Close: only complete when the position is confirmed gone; otherwise
  reconcile and keep the close pending.

## 7. Trial guard and safety

- Trial cutoff is UTC: `now >= cutoff_utc` opens evaluation. Before cutoff,
  status exposes metadata only and evaluator/collector refuse.
- Never open `trial1` caches, compute trial trades/PnL, or copy them.
- Funded size stays `0.00`; funded live requires a registered passing trial
  with a matching Blood code digest.
- Live trading is disabled by default; mutations require auth/idempotency/
  guards; bind loopback only.
