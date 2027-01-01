# Blood Rebuild Slice 1: Market data and indicators — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build `packages/market` with closed-bar `BarSeries`, server-to-UTC clock, causal indicators/features, structure detectors, quote quarantine, CSV/JSON loaders, and the market gateway seam. Includes F4 RSI fix and forming-bar leak tests.

**Architecture:** New `ta_market` package depending on `ta_domain` (pure) and `ta_state` (for JSON state). Pure indicator math in `ta_market`; I/O gated behind capabilities. Market gateway seam is an interface trait satisfied by `FakeBroker` (tests) and `EaGateway` (later slice). No MT5 runtime.

**Tech Stack:** Blood 0.0.28; first-party `csv`, `regex` (if needed), `std` (`std.time`, `std.json`, `std.sys`, `std.r#test`); `ta_domain`, `ta_state`.

**Spec:** `docs/design.md` §§5.1, 5.2, 7, 8; Slice 0 plan Blood API notes.

## Global Constraints

- Pin `toolchain: "0.0.28"` (already pinned in workspace).
- No Python/Node; fixtures are plain CSV/JSON.
- `trial1` sealed; no trial data touched.
- Live disabled; funded size 0.00.
- Capability minimal: `ta_market` pure core `caps: []` for math; I/O helpers require `std.sys.Fs`/`Clock` via `needs`.
- F4 RSI: RSI returns 100 for zero avg loss with positive gain, 0 for mirror, 50 only when both zero.
- Closed-bar semantics: no forming-bar leakage; leak tests assert refusal.

## Package layout

```
packages/market/
  package.blood          # name ta_market, caps [], test_caps [.Env,.Fs]
  src/
    bar_series.blood     # Bar, BarSeries, closed-bar invariants
    clock.blood          # server offset, UTC conversion (port of market/clock.py)
    indicators.blood     # SMA, EMA, RSI (F4), ATR, MACD, Bollinger, ...
    features.blood       # causal feature vectors
    structure.blood      # swing highs/lows, BOS/CHoCH, order blocks
    quote_quarantine.blood
    loaders.blood        # CSV/JSON bar loaders
    gateway.blood        # MarketData trait seam
    *_tests.blood
```

## Task list

### Task 0: Bootstrap package
- Create `packages/market/package.blood` with name `ta_market`, version `0.1.0`, caps `[]`, test_caps `[.Env, .Fs]`, deps `ta_domain` (path) and `ta_state` (path).
- Create `src/lib.blood` with `namespace ta_market` and `pub fn version() -> str`.
- Write failing smoke test; implement; verify `blood check`/`blood test`.
- Commit: `feat(market): bootstrap package`.

### Task 1: BarSeries (closed-bar)
Interfaces:
- `@derive(Eq, Show) pub struct Bar { pub ts_utc: u64, pub open: f64, pub high: f64, pub low: f64, pub close: f64, pub volume: f64 }`
- `@derive(Eq, Show) pub struct BarSeries { pub timeframe: Timeframe, pub bars: Vec<Bar> }`
- `pub fn new_series(tf: Timeframe) -> BarSeries`
- `pub fn push_closed(mut s: BarSeries, bar: Bar) fails { Malformed }` — rejects if bar.ts not aligned to timeframe boundary or not strictly after last bar; rejects forming bars (ts == now-ish) by requiring caller attests closed via `closed: bool`? Instead: push only accepts bars whose ts < now boundary; provide `push_with_now`.
- `pub fn len(s: BarSeries) -> u64`
- `pub fn last_closed(s: BarSeries) -> Option<Bar>`
- Invariants: bars sorted ascending by ts_utc; no duplicates; each ts aligned to timeframe_seconds.
Commit: `feat(market): add closed-bar BarSeries`.

### Task 2: Server-to-UTC clock
Port `market/clock.py` subset:
- `tick_offset(server_epoch, utc_epoch) -> Option<i64>`
- `save/load_server_offset_seconds` via JSON state file (uses `ta_state` json helpers, not raw).
- `to_utc_epoch(server_epoch, offset_seconds, tz_name: Option<str>) -> f64`
- Constants MAX_OFFSET_SECONDS, ROUND_SECONDS.
- Fail closed on invalid offset.
Commit: `feat(market): add server-to-UTC clock`.

### Task 3: Indicators
- SMA, EMA, RSI (F4 fix), ATR (Wilder), MACD, Bollinger bands, Stochastic.
- All functions take `&BarSeries` (or `&[f64]`) and return `Vec<f64>` aligned to bars (NaN/None for insufficient history represented as Option<f64>).
- F4 RSI test: pure-gain window -> 100, pure-loss -> 0, flat -> 50.
Commit: `feat(market): add indicators with F4 RSI fix`.

### Task 4: Features
- Causal feature vector per bar: returns, volatility, ATR ratio, EMA slopes, etc. No lookahead.
- `pub struct FeatureRow { ... }`
- `pub fn compute_features(series: &BarSeries) -> Vec<FeatureRow>`
Commit: `feat(market): add causal features`.

### Task 5: Structure detectors
- Swing high/low detection (N-bar), BOS, CHoCH, order blocks (basic).
- `pub struct Swing { ts: u64, price: f64, kind: SwingKind }`
Commit: `feat(market): add structure detectors`.

### Task 6: Quote quarantine
- `pub struct Quote { bid, ask, ts_utc, ... }`
- `pub fn quarantine(q: Quote, now: u64, max_age_secs: u64, max_spread: f64) -> QuoteStatus` (Ok/Stale/WideSpread/Invalid).
- Reject non-finite, negative, inverted quotes.
Commit: `feat(market): add quote quarantine`.

### Task 7: CSV/JSON loaders
- `load_bars_csv(path) -> BarSeries` using `csv` package; validates columns time,open,high,low,close,volume; rejects forming (last bar ts < now boundary? offline loader accepts all but marks series `closed_only`).
- `load_bars_json(path)`.
- Fail closed on malformed.
Commit: `feat(market): add CSV/JSON bar loaders`.

### Task 8: Market gateway seam
- `trait MarketData { fn bars(...); fn quote(...); fn account? }` — read-only seam. Define as Blood interface (trait/protocol) per language.
- `FakeMarketData` impl for tests with deterministic fixtures.
Commit: `feat(market): add market gateway seam`.

### Task 9: Forming-bar leak tests
- Tests asserting push of a bar whose ts >= series "now" boundary is rejected; indicators do not include current forming bar; leak test for feature computation.
Commit: `feat(market): add forming-bar leak tests`.

### Task 10: F4 RSI fix test (dedicated)
- Regression test matching legacy audit repro + corrected behaviour.
Commit: `test(market): F4 RSI fix regression`.

## Verification

Each task: `blood pkg lock` (if deps changed), `blood check`, `blood lint`, `blood test`. Commit+push per task. Update handoff after slice.

## Notes

- Blood API specifics (trait syntax, csv package API) to be confirmed by reading first-party package docs / slice-0 patterns during implementation; adjust plan as needed.
- Legacy `market/` read-only reference: clock.py, data_engine.py, features.py, structure.py.
- No `trial1` data access.
