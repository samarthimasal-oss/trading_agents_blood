# Agent handoff

Shared continuation ledger for OpenCode and Kilo. It is tracked in Git so work
resumes from the pushed repository state even when a session or usage limit ends
abruptly.

## Current state

- As of: 2027-01-02
- Slices 1-5 complete (market/causality, strategies/weighted consensus/arbiter/replay,
  risk/sizing/governor/funded/guardian/F1-F4/AI veto, broker/execution idempotency
  and reconcile, research validation/CI/multiple-testing/walk-forward). Integration
  test present. Quant package + CLI `quant kelly`/`quant report` + Claude/Kilo
  plugin scaffolding complete.
- Slice 6 started: `packages/api` has `TradingApi` with public `/api/health`,
  `/api/v1/health` (honest degraded checks until services wire in), bearer and
  `X-Dashboard-Token` auth, constant-time token checks, `/api/v1/auth/login`
  and `/api/v1/auth/me` (empty token = local auth-disabled mode), legacy nested
  error envelope `{error:{code,message,detail}}`, security headers on all
  responses, mutation header/idempotency status codes, idempotency conflict
  detection, idempotent runner/emergency/guardian receipts (including
  `/api/v1/risk/*` aliases), sealed metadata-only `/api/v1/trial/status`, and
  explicit 503 unavailable stubs for unwired data routes. No `/ws`, job queue,
  runner supervisor, real data services, settings/strategy/backtest mutation
  routes, or market query-param routes yet. Forecast baseline, ops watchdog,
  and UI packages are still stubs.
- In progress: Slice 6 API parity (real data services/routes, `/ws`, Lean
  routes, backtest job queue, runner supervisor) is the remaining API work; then
  Slice 8 ops/forecast/CLI wiring. Slice 7 UI is complete as a headless console
  (above); a native window/sidebar/canvas remains manual-walkthrough only.
  Parity matrix rows for remaining legacy test files still need updating.
- CLI `api` command complete (commit 92eddc0, rebased onto 281e9e5 as a5972ca):
  `tradingagents api [--root <dir>] [--port <n>]` serves the loopback HTTP
  control room on 127.0.0.1 (default port 8766). Token comes from
  `TRADING_AGENTS_DASHBOARD_AUTH=off` or `state/dashboard_token.txt` (created
  with 32 random bytes hex-encoded when missing; never printed). Verified live:
  `/api/health` 200, `/api/v1/trial/status` 200 sealed metadata-only with token
  / 401 without, mutation POST 403 without `X-Dashboard-Request`+
  `Idempotency-Key`, and 403 `not_funded` for runner/start while funded size is
  0.00 and the sealed trial has not passed. Token file auto-created in an
  existing state dir (64 hex chars). CLI now declares `ta_api` + `http` deps
  with Net/Scheduler caps and three new parse tests (121 total).
- Branch: `main`
- Last completed commit: 0956b29 (ui: add headless ta_ui console package and console CLI command)
- Working tree: clean at the last completed task
- Verification: `blood pkg lock` (7 verified deps), `blood check` ok, `blood lint`
  (0 findings), `blood test` (134 passed, 0 failed, 0 refused; 48 executed, 86
  cached), `blood build tradingagents_cli.main -o tradingagents.exe` ok. Legacy
  frozen paths/config/state unchanged; `trial1` remains sealed.
- Slice 7 UI complete for the headless console: `packages/ui` (`ta_ui`) models all
  17 views (15 control-room pages + Login + Lean Ledger) with cyclic navigation,
  an honest `LoadState` renderer (Waiting/Unavailable/Unreadable/Data — never
  synthesises data), in-memory dispatch to the real `ta_api.TradingApi` app via
  `http.call`, bearer login, and typed-confirmation gating for dangerous actions
  (`runner/start`, `emergency-close`, `reset-guardian` → `<ACTION>_CONFIRM`) with
  idempotency. CLI gains `console [--root <dir>] [--page <name>]` (resolves token
  from `TRADING_AGENTS_DASHBOARD_AUTH=off` or `state/dashboard_token.txt`,
  never printed). Smoke-verified: 15 data pages render `status: unavailable —
  data source not wired`; Login/Lean Ledger render live `ok` JSON; unknown page
  exits 2; `runner/start` mutation returns 403 `not_funded`. Blood 0.0.28 has no
  GUI toolkit, so the native window/sidebar/canvas remain manual-walkthrough only;
  the design's acceptance (headless outline/text tests for pages and
  unavailable/waiting/error states) is met.
- Note: a real-socket `http.Client` transport (loopback-allowed Reactor config) is
  still unwired; the console uses in-memory dispatch, which exercises the same
  real handlers and auth/idempotency logic.
- Active checkout: `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood`
  (was at e7b9061; the primary `...\trading_agents_blood` clone is canonical at
  a5972ca). Remote `origin/main` also received 281e9e5 (OpenCode API
  auth/error/security parity) which was rebased through; no conflicting CLI
  edits were present remotely.

## Next action

Continue Slice 6 in `packages/api`: add a root/config-aware service layer and
wire real read-only data routes (SQLite journal decisions/events/equity/fills/
trades, config/settings redaction, health/trial checks) with explicit corrupt/
unavailable states replacing 503 stubs. Then add market query-param routes,
strategy/risk/settings/backtest routes, `/ws`, Lean routes, backtest job queue,
and runner supervisor; after that Slice 7 UI pages and Slice 8 ops scheduler/CLI
wiring. Keep `blood check`/`blood lint`/`blood test`/`blood build` green before
each commit.

1. Read `docs/plans/agent-math-spec.md` (frozen definitions/gates) and
   `docs/plans/research-power-plan.md` (research findings).

## Resume protocol

1. **Start:** Read this file first, then run `git fetch origin`,
   `git status --short`, and fast-forward when clean and behind. Continue from
   `Next action`; skip completed work. Treat uncommitted changes as another
   agent's work and inspect before editing.
2. **Work:** Complete one verified task at a time. Update this file in the same
   commit with what changed, the verification result, and the exact next action.
   Follow the repository rules in `AGENTS.md` for tests, commits, and pushes.
3. **Stop:** Commit and push after every completed task so a usage cutoff
   resumes from a remote checkpoint. If stopping mid-task, record the exact
   partial state, touched files, and next command here, and preserve useful work
   in a commit. One agent edits at a time; never overwrite another agent's work
   or force-push.

## References

- `AGENTS.md`: repository rules and commands.
- `docs/design.md`: approved full Blood rebuild design.
- `docs/plans/slice-0-foundation.md`: completed Slice 0 plan and Blood API notes.
- `docs/parity-matrix.md`: legacy test disposition matrix.
- `README.md`: CLI, layout, and safety summary.
