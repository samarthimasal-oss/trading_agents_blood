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
  bearer auth, mutation header/idempotency guards, idempotent runner/emergency/
  guardian receipts, sealed metadata-only `/api/v1/trial/status`, and explicit
  503 unavailable stubs for unwired data routes. No `/ws`, job queue, runner
  supervisor, auth login/me, risk/strategy/backtest routes, or real data services
  yet. Forecast baseline, ops watchdog, and UI packages are still stubs.
- In progress: Slice 6 API parity (canonical error envelope, auth login/me,
  security headers, mutation-guard parity, data services, WS, job queue,
  runner supervisor), then Slice 7 UI pages, then Slice 8 ops/forecast/CLI
  wiring. Parity matrix rows for remaining legacy test files still need updating.
- Branch: `main`
- Last completed commit: `e7b9061` (Slice 6 basic HTTP API)
- Working tree: clean at the last completed task
- Verification: `blood pkg lock` (7 verified deps), `blood check` ok, `blood lint`
  (0 findings), `blood test` (112 passed, 0 failed, 0 refused; 36 executed, 76
  cached), `blood build tradingagents_cli.main -o tradingagents.exe` ok. Legacy
  frozen paths/config/state unchanged; `trial1` remains sealed.
- Active checkout: `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood`
  (synced to `e7b9061`). Secondary clone at
  `C:\Users\Samarth\Documents\trading_agents_blood` is also at `e7b9061` but has
  uncommitted edits in `apps/cli/package.blood` and `apps/cli/src/main.blood`
  (partial `api` CLI command attempt). Preserve/inspect them as another agent's
  work before touching CLI; do not overwrite.

## Next action

Continue Slice 6 in `packages/api`: make the error envelope, auth login/me,
security headers, and mutation-guard status/codes match the legacy contract,
with tests. Then wire real data services and routes, `/ws`, Lean routes, backtest
job queue, and runner supervisor; after that Slice 7 UI pages and Slice 8 ops
scheduler/CLI wiring. Keep `blood check`/`blood lint`/`blood test`/`blood build`
green before each commit.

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
