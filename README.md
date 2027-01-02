# trading_agents_blood

Blood-native rebuild of the legacy `trading_agents` control plane and runtime. The
repository targets Blood `0.0.28` (pinned in `workspace.blood`) and has completed
Slices 0-5 (foundation, market/causality, strategies/replay, risk/governor/guardian,
broker/execution, research/validation) plus the first Slice 6 API increment (bearer
auth/login/me, legacy nested error envelope, security headers, mutation guards,
idempotency conflict checks, and honest degraded health checks).

MT5 remains the broker execution boundary and executes MQL5 EAs only; the legacy
`mql5/` companion stays broker-side. This repository replaces the legacy Python,
React, and Flask control plane and runtime.

Status: Slice 6 in progress (API data services, WebSocket, job queue, and runner
supervisor still being wired); UI and operations/forecast slices follow. Live
trading is disabled, funded position size remains `0.00`, and the legacy `trial1`
trial stays sealed until `2027-01-27 23:59:00` UTC. No Python, Node, `package.json`,
`requirements.txt`, or `node_modules` are used in this repository.

## Build and test

Run from the workspace root:

```powershell
blood pkg lock
blood check
blood lint
blood test
blood build tradingagents_cli.main -o tradingagents.exe
```

## CLI

```powershell
.\tradingagents.exe version
.\tradingagents.exe help
.\tradingagents.exe config check config.example.json
.\tradingagents.exe state init --root <dir>
.\tradingagents.exe state check --root <dir>
.\tradingagents.exe audit-secrets [--root <dir>]
.\tradingagents.exe migrate --from <legacy> --to <blood> --dry-run
```

- `version` prints `tradingagents blood 0.1.0`.
- `help`, `--help`, or no arguments print usage.
- `config check <path>` validates the config and prints `ok: config`, or writes all
  field errors to stderr without echoing secret values.
- `state init --root <dir>` creates `<dir>/state`, opens and migrates the journal
  and control SQLite stores, and prints the initialized paths. Corrupt databases
  fail closed.
- `state check --root <dir>` opens both stores and reports their schema versions
  (`ok: journal schema=2 control schema=1`).
- `audit-secrets [--root <dir>]` scans git history, tracked sensitive paths, and
  local `.log` files from `--root` (default `.`). It exits `1` on any hit.
- `migrate --from <legacy> --to <blood> --dry-run` prints a dry-run plan for safe
  state and bar CSV imports, skipping `trial1` caches, secrets, and `.pkl` files.
  It does not create the target root, and omitting `--dry-run` is a usage error.

Exit codes are `0` for success, `1` for a command failure (including audit hits),
and `2` for usage errors. Command errors are written to stderr.

## Config and state paths

- `config.example.json` is the committed example config. Runtime `config.json`,
  `.env*`, tokens, logs, SQLite files, `.pkl` files, `state/`, and `backups/` are
  ignored and must never be committed.
- State defaults to `<root>/state/agents.sqlite` (journal, schema 2) and
  `<root>/state/dashboard.sqlite` (control, schema 1), both opened in WAL mode.
- Dry-run migration plans target `<blood>/state/imported/<relative>` for safe
  legacy SQLite, JSON state, and `bt_*.csv` bar files. Planning is read-only.
- Migration skips any path containing `trial1` before all other rules, then skips
  secrets, logs, and `.pkl` caches. The legacy `trial1` trial data is never read
  or copied; only the metadata snapshot in
  `research/legacy/trial1_registration.json` is tracked.

## Repository layout

- `packages/domain` (`ta_domain`, pure): timeframes, config parsing, risk profile
  normalization, and legacy baseline/trial metadata.
- `packages/state` (`ta_state`): SQLite journal/control stores and migrations,
  atomic JSON state helpers, and the legacy migration dry-run planner.
- `packages/ops` (`ta_ops`): secret audit scanner and report renderer.
- `apps/cli` (`tradingagents_cli`): command-line entry point.
- `docs/legacy_baseline.json` and `docs/parity-matrix.md`: pinned baseline and
  Slice 0 legacy test parity.
- `docs/agent-handoff.md`: shared OpenCode/Kilo continuation ledger and resume
  protocol; `docs/design.md` and `docs/plans/` hold the rebuild design and slice
  plans.
- `research/legacy/trial1_registration.json`: metadata-only trial registration.

## Safety

- Live trading is disabled; funded position sizing stays `0.00` and funded caps
  only tighten.
- Never commit secrets, `config.json`, `.env*`, tokens, logs, SQLite files,
  `.pkl` files, `state/`, or `backups/`.
- `trial1` is sealed until `2027-01-27 23:59:00` UTC. Never inspect its bars,
  caches, trades, or PnL.
- Do not modify frozen legacy paths, `config.json`, or `state/` in the legacy
  repository.
- Keep package capabilities minimal and do not add Python/Node tooling to this
  repository.
