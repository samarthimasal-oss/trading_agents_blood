# Full Blood rebuild of TradingAgents - design

**Date:** 2026-12-31
**Status:** proposed - awaiting approval
**Scope:** a new, separate Blood repository that rebuilds the non-MQL5 parts of
`trading_agents` in Blood; the existing Python/React repository and its pending
`trial1` data remain untouched.

## 1. Intent

Rebuild the whole TradingAgents repository in Blood so the control plane,
runner, broker bridge, risk and execution logic, research and validation
tooling, HTTP/WebSocket API, operator console, forecasting telemetry, and
operations tooling all run without Python, Node, React, or a browser build
step. The result is a separate, independently testable Blood project that can
be exercised against fake broker fixtures now and, later, against the MQL5 EA
on a demo account.

The existing repository is large: about 231 Python files, 60 TSX files, 472
tracked files, 78 Python test files with roughly 829 test functions, 31 web
test files, and 15 console pages. This is a multi-slice rebuild, not a
single-session port.

## 2. What "everything" means

### In scope

| Existing area | Blood rebuild | Notes |
|---|---|---|
| `core/` models, config, risk profile, quotes, portfolio, governor, guardian, funded preflight/status, reconciler, AI veto, news, notifier, scorecard | `packages/domain`, `packages/risk`, `packages/state` | Same invariants and fail-closed behaviour; AI veto gets a Blood-native artifact format. |
| `market/` data engine, clock, features, structure | `packages/market` | Closed-bar semantics, causal features, server-time to UTC conversion, CSV/JSON loaders. |
| `agents/quant.py` and `strategies/` | `packages/strategies` | Legacy five voters and consensus plus the five independent research engines, arbiter, registry, promotion and pipeline. |
| `execution/` executor, guardian, EA client, EA protocol | `packages/broker`, `packages/execution` | Loopback TCP protocol v1 plus additive v2 broker-data queries; fake broker for tests. |
| `research/` and `validation_gate/` | `packages/research` | Replay, tune, walk-forward, validation statistics, fail-closed gate, scans, trials, manifests, diagnostics and labs. |
| `scripts/` | `packages/research`, `packages/ops` | Labs, audits, trial collector/evaluator, EA install, watchdog and scheduled-task setup. |
| `api/` FastAPI service | `packages/api` | HTTP/WebSocket routes, auth, mutation guards, idempotency, backtest job queue and services. |
| `web/` React console and `leanboard/` observatory | `packages/ui` (native Blood desktop app), `packages/api` (Lean HTTP routes) | All pages and read-only observatory views are Blood code; no JS/TSX/CSS/HTML app. |
| `agents/kronos_agent.py`, `core/kronos_score.py`, `vendors/Kronos` | `packages/forecast` | Blood-native forecast model and scorecard; PyTorch vendor code is not ported. |
| `main.py`, `runner.py`, `dashboard.py`, `backtest.py`, `selftest.py` | `apps/cli`, `apps/dashboard` | One `tradingagents` CLI with equivalent commands and exit codes. |
| `mql5/` | `mql5/` in the new repo | MQL5 is the only non-Blood source, because MetaTrader 5 only runs MQL5 EAs. |

### Out of scope

- Editing the existing Python/React repository's frozen paths, `config.json`,
  `state/`, research artifacts, or `trial1` caches. The only change to the
  existing repository is this design document.
- A line-by-line port of `vendors/Kronos` or PyTorch. Kronos is telemetry-only
  and not an edge; the Blood rebuild provides a deterministic Blood-native
  forecaster behind the same forecast/scorecard contract.
- Replacing MetaTrader 5's EA runtime with Blood. The EA stays MQL5 and remains
  the broker-side validator/executor and position manager.
- New strategy research, parameter tuning, strategy promotion, or changing the
  "no validated positive edge" verdict.
- Live trading cutover. The Blood system defaults to dry-run, keeps live
  disabled, and enforces the funded-profile gate.

### Anti-goals

- A Blood shell that invokes Python, Node, Flask, FastAPI, React, or the
  `MetaTrader5` Python package at runtime.
- Silently falling back to the legacy Python system when a Blood feature is
  missing.
- Treating corrupt, stale, or unavailable data as flat/zero/healthy.
- Retrying an ambiguous order automatically instead of reconciling.
- Bypassing the EA's independent risk checks or the Blood risk governor.
- Reading or printing `trial1` bars/PnL before `2027-01-27 23:59:00` UTC.
- Committing secrets, `config.json`, `state/`, logs, or tokens.

## 3. Constraints and safety invariants

1. **Trial isolation.** The pending `trial1` trial is sealed until
   `2027-01-27 23:59:00` UTC. Blood `trial status` exposes only registration,
   decision, cutoff, evaluation-open flag and source-digest metadata; it must
   not open or parse `state/bt_XAUUSD_trial1.csv`, the trial signal cache, or
   compute interim trades/PnL. `evaluate`/`replay`/`backtest` refuse `trial1`
   before the cutoff. Tests use synthetic temp files only.
2. **Existing repo untouched.** No changes to the frozen Python source tree
   (`agents`, `core`, `execution`, `market`, `research`, `strategies`,
   `main.py`, `runner.py`), `config.json`, `state/`, or the existing EA. The
   new Blood project lives in a separate sibling directory/repository.
3. **No live risk.** Live mode is off by default; funded size stays `0.00`;
   funded live start requires a Blood-registered passing trial with a matching
   Blood code digest. `trial1` and historical Python trial records do not
   authorize Blood live trading.
4. **Broker safety.** All broker orders go through the MQL5 EA, which keeps its
   own validation, idempotency, broker-side SL/TP, reconciliation and
   disconnect grace behaviour. Blood can only send intents, close requests,
   halt/resume and reconciliation views over loopback.
5. **Secret hygiene.** `config.json`, `state/`, tokens, logs and model
   credentials are never committed; API payloads and logs redact secrets; the
   secret audit is part of the acceptance checks.
6. **Local-first.** Bind loopback only; refuse non-loopback binds; bearer auth
   on by default; mutation guards and idempotency keys stay enforced.
7. **No Python/Node runtime.** The new repository has no Python, Node,
   `package.json`, `requirements.txt`, or `node_modules` dependency for build
   or runtime. Development-only parity fixtures may be generated from the
   legacy repo, but committed fixtures are plain JSON/CSV and Blood tests do
   not execute Python.
8. **Toolchain.** Pin Blood `0.0.28` in `workspace.blood`; use first-party
   Blood packages (`http`, `sql`/`sql.sqlite` or `bsqlite`, `csv`, `regex`,
   `time`, `ui`/`ui.app`, `log`, `config` if needed) and keep capability lists
   minimal. Avoid early/unaudited crypto/TLS packages for production paths;
   loopback traffic uses the existing token protocol.

### 3.1 Parity baseline and legacy snapshot

The functional parity baseline is the `simplify/agent-filters` branch at
commit `4d06e18` (the current worktree). It is the only tree containing the
Lean Ledger, `validation_gate/`, consensus diagnostics, the execution-risk
audit, and the active lean live cycle. The `main` branch at `297602b` has one
newer research-record commit that the branch lacks; those research artifacts
are imported as read-only legacy history (see §3.6), not used as a code
baseline. The new Blood repo commits a `legacy_baseline.json` manifest with
the reference commit, branch name, and SHA-256 of every legacy source file it
uses for fixture derivation. The legacy trees stay frozen while fixtures are
generated; no fixture generation writes into either legacy tree.

### 3.2 Intentional safety divergences from the legacy frozen code

The execution-risk audit
(`docs/reports/execution-risk-audit-2026-12-24.md`) reproduced four unfixed
defects in the frozen legacy code: F1 risk budget breached by price movement
between plan and execution, F2 risk sizing ignores the executor's
freeze-distance minimum, F3 a close exception can skip opposite-consensus
exits, and F4 RSI maps pure-gain/pure-loss windows to 50. Blood **fixes all
four** rather than shipping known risk-budget and close-path bugs:

- risk sizing and execution use one broker minimum-distance definition
  (including `freezing_level`) and size from the actual execution quote/final
  stop, or reject/resize if the stop distance changes materially;
- close preparation/sending catches broker errors, reconciles whether the
  position is actually gone, and never marks an exit processed before close
  handling completes or aborts later symbols;
- RSI returns 100 for zero average loss with positive gain, 0 for the mirror
  case, and 50 only when both are zero.

These are documented intentional divergences, with corrected-behaviour tests
plus the legacy audit reproducers preserved as regression fixtures. Blood's
default replay uses the corrected semantics. Legacy `trial1` remains bound to
the original frozen Python code; Blood does not claim bit-identical legacy
evaluation results for that trial.

### 3.3 `trial1` registration, guard and post-cutoff behaviour

Blood commits a frozen metadata-only snapshot of the `trial1` registration
from the legacy trial registry and constants: trial id, family, hypothesis,
symbol, timeframe, cache tag, cutoff, earliest evaluation, gates, costs and
the registered legacy `code_digest` (`af9e062a9b4bdf328e1a0d2ea599f3b57191e685387ff175b06d10343289bc04`).
No bars, signals, trades, PnL or cache contents are included. `TrialGuard`
reads only this snapshot plus the clock, so the Blood repo needs no runtime
legacy root.

- Before `2027-01-27 23:59:00` UTC, `trial status` returns only the allow-listed
  registration/coverage metadata and `evaluation_open: false`; status does not
  open any cache file. `source_digest_matches` is reported for Blood's own
  source digest against Blood's registered manifest; the legacy registered
  digest is shown as recorded metadata. If the operator explicitly configures
  a legacy root, Blood may compute a read-only legacy digest match for display,
  but it is never required and never opens `trial1` caches.
- `evaluate`, `replay`, `backtest` and `collect` refuse `trial1` before the
  cutoff. After the cutoff, `evaluation_open` becomes true, but Blood still
  never opens legacy `trial1` caches automatically. The original Python
  evaluation stays owned by the untouched legacy repo. Blood's rebuilt
  evaluator handles Blood-native trial caches and synthetic fixtures; an
  imported legacy evaluation result may be displayed read-only and labelled
  `legacy_python`, never as a Blood result and never as live-trading
  authorization.

### 3.4 Live lean cycle versus research replay

Blood's live/paper runner matches the branch's active lean behaviour: it runs
the five quant voices only and keeps broker SL/TP, opposite-consensus closes,
sizing, leverage/margin/equity checks, quote quarantine, the Guardian, the
independent risk governor, the funded gate and dormant V2 behaviour. Removed
from the live path: dead-market ATR veto, UTC trading-hours gate, same-symbol
entry cooldown, legacy news blackout, Kronos voting/confluence/exit-watch, and
live partial/breakeven/trailing/time-stop management. Old config keys remain
accepted.

The research replay keeps the historical full model (partial close at 1R,
forced breakeven, ATR trailing, time stop, cooldown, dead-market filter) so
existing research remains comparable. The two modes are separate seams and
separate test suites; a replay-only rule must not leak into the live path.

### 3.5 Parity acceptance rule

Acceptance is a curated behaviour parity matrix, not a requirement to port all
829 Python tests or 31 web tests one-for-one. Every legacy test file is mapped
in `docs/parity-matrix.md` to one of: ported as a Blood golden/behaviour test;
intentionally changed (with the reason, e.g. F1-F4 fixes, Blood-native AI veto,
native UI, sealed-trial metadata); or not applicable (Python/JS-specific
harness). The matrix must cover every active in-scope subsystem and every
safety/failure-mode behaviour. A slice is accepted only when its matrix rows
are ported or explicitly dispositioned and its Blood tests pass.

### 3.6 Legacy research history and offline bars

- The new repo commits read-only snapshots of the legacy research evidence:
  the trial registry rows (metadata; sealed-trial fields filtered to the
  allow-list), the Lean Ledger dossier JSON files
  (`docs/external-repos-2026-12-23.json`,
  `docs/research-labs-2026-12-24.json`,
  `docs/validation-gate-policy-2026-12-24.json`) and the reports the views
  reference. Blood seeds its own append-only trial registry with the legacy
  rows marked `origin: "legacy_python"` and immutable; new Blood trials append
  with `origin: "blood"`. DSR/PBO multiple-testing corrections therefore keep
  counting the historical failed/sealed trials, while legacy rows never
  authorize Blood live trading.
- `migrate` imports legacy SQLite/JSON state and non-trial closed-bar CSV
  caches (`state/bt_*.csv` excluding anything matching `trial1`) read-only
  into a fresh Blood bar store under the new repo's ignored `state/`, with a
  manifest. Python signal caches are never imported; Blood rebuilds signals
  deterministically from bars. `trial1` bar/signal caches are never copied or
  read. Research/backtests can run offline from the Blood bar store or
  committed synthetic/representative CSV fixtures; live bars come from EA v2.

### 3.7 Demo smoke boundary

Automated acceptance is entirely fake-broker based plus MQL5 compile with 0
errors/0 warnings. The supervised PAPER-mode MQL5 v2 demo smoke requires a
running demo terminal, EA attach and whitelist steps, so it is an
operator-run acceptance checklist documented in the repo, not an agent/CI
gate. It never runs LIVE and never touches `trial1`.

## 4. Approaches considered

### A. Parallel parity rebuild, slice by slice (chosen)

Create a separate Blood workspace alongside the Python repo. Rebuild one
vertical slice at a time, with parity fixtures and tests derived from a mapped
subset of the existing Python and web tests (see §3.5). Leave frozen paths and
`trial1` untouched. The legacy system stays available as a reference and safe
fallback during development.

Trade-off: slower and temporarily duplicates maintenance, but every slice is
testable, failures are localized, and no live behaviour changes during the
rebuild.

### B. Clean-slate Blood-native redesign

Build a new Blood architecture from the architecture docs and roadmap rather
than matching existing behaviour. Faster to write modern code, but high risk of
behaviour drift in risk, execution, research validation, and trial handling,
and much harder to prove parity for a trading system.

### C. In-place cutover after `trial1` unlocks

Wait until after 2027-01-27 23:59 UTC, then replace the Python/React code inside
the existing repo with Blood. One repo and one cutover, but blocked for weeks
and followed by a high-risk big-bang rewrite with no working Blood system until
most of it lands.

**Chosen: A.** It respects the pending trial, keeps the legacy system safe, and
turns the mapped legacy test behaviours into a concrete acceptance matrix.

## 5. Architecture

### 5.1 Repository and workspace

New sibling repository/directory: `trading_agents_blood` (GitHub
`samarthimasal-oss/trading_agents_blood`). It is a Blood workspace pinned to
Blood `0.0.28`:

```text
trading_agents_blood/
  workspace.blood
  packages/
    domain/       pure types, config schema/defaults, risk profile, clock,
                  timeframes, money/price math, errors, ids
    state/        SQLite journal/control DBs, migrations, atomic JSON state,
                  corrupt-state reporting, legacy read-only importer
    market/       closed-bar BarSeries, indicators, features, structure,
                  quote quarantine, CSV/JSON loaders
    strategies/   legacy five voters/consensus, five research engines,
                  arbiter, registry, promotion, strategy pipeline
    risk/         risk agent, governor, guardian, funded preflight/status,
                  portfolio heat/correlation, news guard, notifier
    forecast/     Blood-native forecast model, cache, grading, scorecard
    broker/       EA protocol v1/v2, loopback TCP client/server, fake broker,
                  reconciliation
    execution/    order intents, executor, trade journal, position sync
    research/     replay, walk-forward, tune, validation stats/gate, scans,
                  forward test, trials, manifest, diagnostics, labs, trial guard
    api/          HTTP/WebSocket server, auth, mutation guards, services,
                  routes, Lean Ledger routes, backtest job queue
    ui/           native Blood desktop console and Lean Ledger view
    ops/          CLI commands, supervisor/watchdog, EA install, scheduled
                  tasks, secret audit, migration
  apps/
    cli/          `tradingagents` executable (entry)
    dashboard/    combined API + console launcher
  mql5/           MQL5 EA gateway (protocol v1 + v2 data queries)
  config.example.json
  docs/
```

Dependency direction is acyclic: `domain` -> `market` -> `strategies` ->
`risk`/`research`; `state` is used by `execution`, `api`, `research` and `ops`;
`broker` -> `execution`; `api` depends on the service packages; `ui` talks to
the `api` contract over loopback and does not import broker/execution internals.
Capabilities are declared per package: pure packages have `caps: []`; `state`
gets Fs/Clock/Random; `broker` gets Net/Fs/Clock; `api` gets Fs/Net/Clock/Env/
Process/Scheduler as needed; `ui` gets only what it needs to talk to the API
and open its window.

### 5.2 Key interfaces and seams

Design modules around small interfaces with deep implementations:

- **`Config`**: parse and validate the existing `config.example.json` shape;
  unknown top-level keys tolerated; all errors returned together; secrets
  redacted from summaries; writes backed up and refused while runner active.
- **`StateStore`**: owns SQLite schemas, migrations, transactions and queries
  for the trading journal and dashboard/control DB. Separate databases as today
  so dashboard writes cannot corrupt the trading journal. JSON state files use
  atomic replace and shape validation.
- **`MarketData`**: closed-bar `BarSeries`, causal features, structure, quote
  quality, server-to-UTC clock. Live adapter is the EA gateway; offline adapter
  reads CSV/JSON caches. No forming-bar leakage.
- **`Broker`**: one interface for positions, account, bars, ticks, symbols,
  history, intents, closes, halt/resume and reconcile. Adapters: `EaGateway`
  (loopback TCP protocol) and `FakeBroker` (deterministic fixtures).
- **`StrategyEngine`**: returns a proposal, never an order. Legacy five-voter
  consensus and the five independent engines share the pure indicator layer.
- **`RiskPolicy` / `RiskGovernor`**: only reduces risk and can veto; evaluates
  sizing, spread/quote quarantine, exposure, daily loss, drawdown and funded
  rules in the live lean path; research replay applies its historical cooldown
  and dead-market model through a separate replay policy; persists
  lockouts/state across restarts. Both paths use the F1-F4 corrected semantics.
- **`OrderRouter` / `Executor`**: idempotent intents, ack/reject/unknown
  handling, reconciliation, fill/trade journaling, MFE/MAE; never retries
  unknown automatically.
- **`ResearchEngine`**: deterministic replay with next-bar fills, gaps, costs
  and explicit validation gates; emits manifests with data/config/code hashes.
- **`ForecastModel`**: causal forecast path, direction, move, agreement,
  out-of-distribution and path-sanity checks; cache and scorecard at 1/4/16
  bars. `BloodBaseline` is the rebuilt model.
- **`ApiService`**: read/write services with explicit unavailable/corrupt
  states, auth, idempotency and audit; UI consumes this contract.
- **`TrialGuard`**: central clock-based sealed-trial guard used by status,
  evaluator, research CLI and API; reads the committed metadata-only `trial1`
  snapshot and never opens legacy caches.

### 5.3 Runtime processes

1. **Runner** (`tradingagents run --dry-run`): owns the trading cycle, EA
   gateway connection, risk/guardian, journal writes and `state/live.json`.
   Live is refused by default; dry-run is the default and only paper mode is
   supported in the rebuild until gates pass.
2. **API server** (`tradingagents api`): loopback HTTP/WebSocket control room
   on `127.0.0.1:8766`; serves `/api/v1/*` and `/ws`; can start/stop the
   runner process and queue research jobs by spawning the Blood CLI.
3. **Native console** (`tradingagents console`): Blood `pkg/ui` desktop window
   connecting to the API; `tradingagents dashboard` launches API + console.
4. **Lean observatory** (`tradingagents leanboard`): read-only loopback HTTP on
   `127.0.0.1:8767` with `/api/health`, `/api/board`, `/api/voices/{symbol}`
   and a Blood-rendered read-only view; no mutation routes.
5. **EA gateway** (`tradingagents ea-server`): loopback TCP listener for the
   MQL5 EA; also used by the runner.
6. **Research jobs**: Blood CLI subprocesses spawned by the API job queue (one
   at a time, capped queue, log tail, status persisted in the control DB).

### 5.4 Broker gateway and MT5 boundary

The existing Python `MetaTrader5` package is a CPython extension
(`_core.cp312-win_amd64.pyd`), not a stable C ABI; Blood cannot call it
directly. The existing repo already has the right boundary: a native MQL5 EA
speaking authenticated loopback JSON lines. The Blood rebuild extends that
boundary:

- Keep protocol v1 messages unchanged (`hello`, `heartbeat`, `intent`, `ack`,
  `reject`, `position_update`, `close_request`, `reconcile_request`/
  `reconcile_result`, `halt`, `resume`, `resync`), token auth, sequence numbers,
  1 MiB frame cap, loopback-only binding and idempotency keys.
- Add additive v2 read-only broker-data requests: `bars_request`/`bars_result`
  (closed bars by symbol/timeframe/count), `tick_request`/`tick_result`,
  `symbols_request`/`symbols_result` (point/digits/tick value/tick size/volume
  min/max/step/stops level/filling modes), `account_request`/`account_result`,
  and `history_request`/`history_result` (deals/orders for the bot magic).
- The EA remains authoritative for order validation, broker-side SL/TP,
  position management, daily lockout state and reconnect behaviour. Blood never
  bypasses it.
- If a v1-only EA is attached, bridge smoke/reconcile still works; market-data
  pages and live signal cycles report the missing v2 capability instead of
  inventing data. The new repo ships the v2 MQL5 sources and an `ops ea`
  install/compile command.
- Tests use a deterministic `FakeBroker` over the same protocol; optional
  manual demo smoke keeps `InpMode=PAPER` and never runs LIVE.

### 5.5 Forecasting

Kronos is a PyTorch model with a tokenizer/transformer and Hugging Face
weights; PyTorch is not a Blood runtime dependency and Kronos is explicitly
telemetry-only (no vote, no exit trigger). The rebuild therefore does not port
`vendors/Kronos` or promise bit-identical PyTorch outputs. `packages/forecast`
provides:

- A Blood-native causal ensemble forecaster (`BloodBaseline`) using only
  closed-bar returns, drift/volatility/ATR/EMA structure and deterministic
  seeded scenario resampling to produce a median OHLC path, direction, move,
  agreement, out-of-distribution and path-sanity fields.
- The same cache/grading/scorecard contract: multi-timeframe cache, grading at
  1/4/16 bars, pending queue, calibration bins (Brier/ECE), unanimous vs split
  ensembles, per-timeframe/horizon summaries.
- New Blood state files (`forecast_tf_cache.json`, `forecast_score.json`).
  Legacy `kronos_*` files can be imported read-only for historical display and
  are clearly labelled legacy; API route names such as
  `/api/v1/learning/kronos-scorecard` are preserved for compatibility, with a
  `model_kind: "blood_baseline"` field.
- No forecast value can vote in consensus, change risk or trigger an order.

### 5.6 AI veto

The legacy AI veto loads a pickled sklearn/joblib estimator. Blood will not
unpickle Python artifacts. The rebuild defines a Blood-native, reject-only
artifact contract (JSON metadata plus simple linear/logistic weights or a
documented Blood binary format) with feature names, threshold, trained date,
positive class and OOS AUC. Loading fails closed when enabled if the artifact
or metadata is missing, malformed, or below `min_oos_auc`; it can only
allow/reject an already-selected setup and never chooses direction, size,
entry, stop or target. The AI Veto page reports disabled/unavailable honestly;
legacy pickle files are refused with a clear reason. No model artifact exists
in the current repo (`models/` is absent), so default behaviour stays disabled.

### 5.7 State, config and migration

- New Blood state lives under the new repo's `state/` (ignored). SQLite uses
  the `sql`/`sql.sqlite` seam (or `bsqlite` if the higher-level package is
  limiting), WAL mode, schema migrations and explicit busy/locked error
  reporting.
- Journal tables mirror `decisions`, `events`, `evaluations`, `fills`,
  `equity_log`, `guardian_state`, `trades`; control tables mirror `audit`,
  `idempotency`, `backtest_jobs`; add `schema_migrations`.
- JSON state mirrors `live.json`, `executor_state.json`,
  `strategy_overrides.json`, `governor_state.json`, `news_calendar.json`,
  `dashboard.json` (PID), logs and forecast cache/scorecard. Corrupt/wrong-shape
  files are reported as unreadable/unavailable, never as empty healthy state.
- `tradingagents migrate --from <legacy root> --to <blood root> --dry-run`
  imports legacy SQLite/JSON state and non-trial closed-bar CSV caches
  read-only into a fresh Blood state; it never writes the legacy root, never
  imports tokens/secrets, never imports Python signal caches, and never copies
  or reads `trial1` caches. Legacy research registry/evidence snapshots are
  committed baseline data, not runtime-imported secrets. Existing `config.json`
  is not imported automatically; the operator copies/configures the Blood
  repo's own ignored config.
- `config.example.json` mirrors the current config surface (mt5, trading,
  agents, kronos/forecast, news, telegram, risk, strategies, backtest, ea, ai,
  logging), including legacy keys accepted for compatibility. Blood writes
  only the Blood config, never the legacy one.

### 5.8 API and auth

`packages/api` preserves the existing `/api/v1/*` contract: health/auth,
overview/account/positions/orders/decisions/events/equity/fills, runner
start/stop, risk/governor/emergency-close/reset-guardian, settings, strategies
and signal/replay, backtests, market quote/candles/overview, committee, funnel,
learning summary/trades/forecast scorecard, trial status, edge status, math
diagnostics, AI status, system info/logs, and `/ws`. Lean routes
(`/`, `/favicon.svg`, `/api/health`, `/api/board`, `/api/voices/{symbol}`)
remain available on the read-only observatory listener.

Auth stays bearer-token based: token generated once at
`state/dashboard_token.txt`, `state/dashboard_auth.json` or
`TRADING_AGENTS_DASHBOARD_AUTH=off` for loopback local use; token value is
never printed; WebSocket authenticates in its first message; mutation routes
require `X-Dashboard-Request: 1` and an `Idempotency-Key`; mutations are
audited. Bind is loopback-only and non-loopback binds are refused. Constant-time
comparison and token redaction are required.

### 5.9 Native console

`packages/ui` is a Blood `pkg/ui` native desktop application (window, sidebar,
canvas charts, tables, forms, dialogs, toasts, headless test shell). It covers
all 15 Control Room pages plus the Lean Ledger observatory view:

Overview, Risk Centre, Settings, Live Trading, Committee, AI Veto, Strategy
Desk, Market Intelligence, Backtesting, Learning Centre, Signal Funnel, Trade
Journal, Math Diagnostics, System & Logs, Edge Adaptation, Login, and Lean
Ledger (board/voices/consensus quality and stability/research dossier).

The console only calls the Blood API; business logic is not duplicated. Pages
show explicit waiting/unavailable/unreadable states; empty data is not
synthesised; dangerous actions require typed confirmation and never default to
live. Live pages refresh from the API snapshot/WS contract; a polling fallback
is acceptable if the Blood WebSocket client is not used.

## 6. Key calls made in this design

These are builder calls, listed so they can be checked or overridden during
review:

1. New repo/name: sibling `trading_agents_blood` under
   `samarthimasal-oss/trading_agents_blood`; existing repo untouched except
   this design doc.
2. UI: native Blood desktop console (`pkg/ui`) instead of a browser/React app;
   HTTP API and Lean observatory endpoints remain available for programmatic
   and browser read-only use.
3. MT5: keep MQL5 as the only non-Blood source and extend the EA protocol with
   additive v2 broker-data queries; no Python `MetaTrader5` runtime.
4. Forecast: replace PyTorch Kronos telemetry with a Blood-native deterministic
   ensemble forecaster; preserve scorecard/telemetry contract and labels; no
   vendor port.
5. AI veto: new Blood-native reject-only artifact format; refuse legacy pickle
   artifacts and fail closed when enabled.
6. State: new Blood SQLite/JSON schema with a read-only legacy importer; no
   automatic config/secret import; `trial1` caches never imported.
7. Trial1: hard sealed guard; status exposes registration metadata only before
   the cutoff; evaluator/collector tests use synthetic fixtures.
8. No Python/Node runtime or legacy fallback in the new repo.
9. Capability-minimal Blood packages; pin Blood 0.0.28 and package lock; use
   first-party packages where they fit.
10. Numeric parity: exact/tolerant golden fixtures for deterministic
    algorithms; stochastic routines use a documented Blood RNG and fixed-seed
    Blood goldens plus property/interval checks rather than Python RNG
    bitstreams.
11. Baseline: `simplify/agent-filters` at `4d06e18`, with `main`'s newer
    research records imported as read-only history; a committed manifest pins
    the reference files.
12. Safety fixes: F1-F4 from the execution-risk audit are fixed in Blood as
    intentional documented divergences, not reproduced.
13. Live versus replay: live/paper follows the lean cycle (five voices, no
    cooldown/dead-market/live management); research replay preserves the
    historical full model.
14. Trial1: metadata-only committed snapshot and hard guard; Blood never
    opens legacy `trial1` caches, before or after cutoff; the legacy evaluator
    remains owned by the untouched Python repo.
15. Parity scope: a mapped behaviour matrix covering every active subsystem
    and safety case, with every legacy test file dispositioned, not a
    one-for-one port of all legacy tests.
16. History and bars: legacy trial registry/evidence JSON and non-trial bar
    CSVs are imported read-only/seeded; Python signal caches are never
    imported and are rebuilt by Blood.
17. Demo smoke: the PAPER MQL5 demo walkthrough is an operator-run checklist;
    automated acceptance uses `FakeBroker` and MQL5 0/0 compile.

## 7. Parity and verification strategy

- **Golden fixtures and parity matrix.** `docs/parity-matrix.md` maps every
  legacy test file to ported, intentionally changed (with reason), or not
  applicable. Convert representative legacy tests, CSV/JSON fixtures and
  report artifacts into plain fixtures in the new repo. Tests compare outputs
  with explicit tolerances (exact for orders, risk, JSON shapes, gate
  decisions and auth; small numeric tolerance for indicators/statistics;
  documented RNG policy for bootstrap/Monte Carlo). F1-F4 regression fixtures
  assert the corrected safety behaviour.
- **Slice gates.** Every slice must pass `blood check`, `blood lint`,
  `blood test` and relevant builds before the next slice starts. A slice is
  not complete if it only compiles.
- **Fake broker integration.** Run protocol, runner, risk, guardian,
  reconciliation and API tests against `FakeBroker` with a fake clock; no MT5
  required for CI. Include timeout/unknown/reconcile, token redaction, frame
  limits, sequence gaps and reconnect cases.
- **Failure-mode tests.** Corrupt/missing/wrong-shaped config, SQLite and JSON
  state must report unavailable/degraded and fail closed for mutations, never
  zero/empty/healthy. Test `config.json` wrong top-level shapes, missing
  runner PID, corrupt overrides, corrupt scorecards, unreadable journals.
- **Safety tests.** Trial guard refuses pre-cutoff access; secret audit finds
  zero credentials; funded live gate refuses without a Blood pass trial;
  non-loopback bind refused; live start returns `403 live_disabled`; mutation
  guards/idempotency enforced; no automatic retry of unknown intents.
- **UI tests.** Headless `pkg/ui` tests assert rendered outline/text for each
  page and for unavailable/waiting/error states; verify navigation, controls,
  confirmation dialogs and token login. No browser/JS test runner.
- **Manual demo smoke (operator hand-off).** Supervised PAPER-mode demo
  checklist for the MQL5 v2 EA: hello/heartbeat, bars/account query, dry-run
  intent + duplicate ack, bridge restart/reconcile, no mismatches, no live
  orders. Never run LIVE. It is documented and handed to the operator, not an
  agent/CI gate.
- **Acceptance before completion.** Full Blood test suite, lint/check/build,
  completed parity matrix, secret audit, trial guard audit, state migration
  dry-run, MQL5 compile 0 errors/0 warnings, and a clean git status/commit/push
  report.

## 8. Delivery slices

Each slice ends with a working, tested increment and a commit/push report.
Dependencies are ordered so later slices build on verified earlier ones.

| # | Slice | Main deliverables | Exit criteria |
|---|---|---|---|
| 0 | Bootstrap and foundation | New Blood workspace/repo, pinned toolchain, `legacy_baseline.json` manifest, `domain` config/types/clock/risk profile, `state` SQLite/JSON/migrations/import skeleton, CLI skeleton, secret audit | Workspace builds/tests; config schema parity fixtures pass; corrupt-state rules tested; baseline manifest pinned; no secrets tracked. |
| 1 | Market data and indicators | Closed-bar BarSeries, server-to-UTC clock, features, structure detectors, quote quarantine, CSV/JSON loaders, market gateway seam | Indicator/feature/structure parity fixtures pass; forming-bar leak tests fail closed; quote quarantine tests pass; F4 RSI fix tested. |
| 2 | Strategies and replay | Legacy five voters/consensus, five research engines, arbiter, registry/promotion, pipeline, causal replay engine, separate live-lean and historical-replay policies | Strategy/vote/consensus/arbiter/replay parity fixtures pass; next-bar fills, gaps, costs, SL-first, partial/BE/trail/time-stop tested in replay; lean live policy excludes removed gates. |
| 3 | Risk, guardian, governor, funded | Risk sizing/gates, risk governor persistence, guardian lockouts, funded preflight/status, portfolio heat/correlation, news guard, notifier, AI veto Blood format, reconciler, F1/F2/F3 fixes | Sizing/risk/funded/guardian parity tests pass; F1-F4 corrected behaviour tested; restart lockout persistence; fail-closed AI veto; funded live gate refuses without pass trial. |
| 4 | Broker gateway and execution | EA protocol v1/v2, TCP server/client, fake broker, executor/order router, trade journal, MQL5 v2 gateway sources, `ops ea` install/compile | Protocol/idempotency/reconcile/reconnect/token tests pass; MQL5 compiles 0/0; fake-broker smoke passes; no live orders. |
| 5 | Research and validation | Manifest/repro hashing, backtest/tune/walkforward, validation stats and fail-closed gate, signal information, edge scan, forward test, trials registry seeded with legacy history, htf_smc, measure_upgrade, math diagnostics, labs, trial guard/evaluator | Golden numeric/gate parity fixtures pass; trial1 guard tests pass with synthetic data and metadata-only snapshot; reports embed manifests; trials append-only; legacy rows immutable. |
| 6 | HTTP/WebSocket API | Blood `http` server, auth, mutation guards/idempotency, all `/api/v1/*` services/routes, `/ws`, Lean routes, backtest job queue, runner supervisor | API contract fixtures pass; auth/WS/mutation tests pass; corrupt/unavailable states reported; loopback-only; job queue runs Blood CLI workers. |
| 7 | Native console and Lean Ledger | `pkg/ui` app with all 15 pages + Login + Lean Ledger view, charts, tables, forms, dialogs, toasts, headless tests | Headless UI tests pass for pages and error/waiting states; manual walkthrough of core flows; no JS/HTML/CSS/React app. |
| 8 | Forecast and operations | Blood-native forecaster, cache/grading/scorecard, multi-timeframe flow, `ops watchdog`, scheduled tasks, migration command, docs/README/protocol v2 | Forecast/scorecard tests pass; watchdog/tasks tested in temp/sandbox; migration dry-run clean; docs complete. |
| 9 | Integration and cutover readiness | Full suite, completed parity matrix, secret/trial/frozen-path audits, performance sanity, operator PAPER demo checklist, release tag, GitHub push | All automated gates green; live remains disabled/funded remains No; `trial1` untouched; repository URL/branch/commit/push reported; operator checklist handed off. |

## 9. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Scope is very large (hundreds of tests, 15 pages, research suite) | Slice-by-slice vertical increments; parity fixtures; stop at each gate; do not start a slice without previous gate green. |
| Blood language/packages less mature than Python/React | Pin Blood 0.0.28; prefer first-party packages; isolate seams (`StateStore`, `Broker`, `ApiService`, `ForecastModel`) so an early package can be replaced; write tests before relying on FFI/UI. |
| MQL5 protocol extension could disturb the safe EA | Additive v2 messages only; keep v1 untouched; keep EA validation/risk/position management authoritative; fake-broker tests; compile 0/0; PAPER-only demo smoke; never modify existing EA. |
| Numeric drift in indicators/statistics | Golden fixtures with explicit tolerances; deterministic algorithms first; fixed-seed Blood RNG and property tests for stochastic routines; gate decisions compared on fixtures. |
| No MT5 in automated tests | `FakeBroker` + fake clock + synthetic fixtures; optional manual PAPER smoke documented; no test depends on a live terminal. |
| Native UI parity is large | Functional parity first, visual polish later; headless outline tests; shared API contract; explicit unavailable states. |
| Trial data leakage | Central `TrialGuard`; no trial1 cache import; status allow-list; tests that assert pre-cutoff refusal; code review check for trial paths. |
| Secret leakage during migration/logging | Redaction layer; never print token/password; secret audit in CI; no config/secret auto-import. |
| Performance of Blood research on 12k+ bars | Measure on real fixture sizes; use `std.tasks` for independent work; avoid quadratic hot paths; record benchmark in docs; optimize only after parity. |

## 10. Definition of done

- A separate GitHub repository exists at the agreed location with the Blood
  workspace and all packages/apps/MQL5 gateway sources.
- Every in-scope existing subsystem has a Blood implementation and a parity
  fixture/test; no Python/Node runtime is required to build or run it.
- `blood check`, `blood lint`, `blood test` and required builds pass across the
  workspace; the full test suite is green.
- MQL5 gateway compiles with 0 errors/0 warnings; fake-broker smoke passes
  without live orders; the operator PAPER demo checklist is documented and
  handed off.
- API routes, auth, mutation guards, WebSocket and Lean routes match the
  contract; native console covers all pages and honest unavailable states.
- Secret audit clean; trial guard tests prove no `trial1` bars/PnL access
  before `2027-01-27 23:59:00` UTC; legacy repo frozen paths/config/state
  unchanged; live disabled; funded size `0.00`; no validated positive edge
  claim.
- README, architecture, protocol v2, operations, migration and slice parity
  docs are committed; final commit/push report includes repository URL, branch,
  commit hash and verified push result.
