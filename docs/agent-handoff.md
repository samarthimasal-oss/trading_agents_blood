# Agent handoff

Shared continuation ledger for OpenCode and Kilo. It is tracked in Git so work
resumes from the pushed repository state even when a session or usage limit ends
abruptly.

## Current state

- As of: 2027-01-01
- Slice 1 complete; Slice 2 core complete (voters, consensus, engines, arbiter, replay, registry, policies, pipeline); Slice 3 sizing/governor/funded/guardian modules added; All 10 slice packages scaffolded; market/strategies/risk/broker/execution/forecast/ops/api/ui implementation in progress; remaining: ops scheduler, api routes, UI pages, CLI wiring, integration
- In progress: Slice 1 core implemented (BarSeries, indicators F4, clock, quarantine, loaders, features, structure, gateway); remaining tests/docs
- Branch: `main`
- Last completed slice commit: `90fc77a0df16c01157bfb329b9fe625fdcb549a7`
- Working tree: clean at the last completed task
- Verification: `blood pkg lock`, `blood check`, `blood lint`, `blood test`
  (43 passed, 0 failed, 0 refused), `blood build tradingagents_cli.main -o
  tradingagents.exe`, CLI smoke, and `audit-secrets` all green. Legacy frozen
  paths/config/state are unchanged; `trial1` remains sealed.
- Active checkout: `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood`.
  A second clone may exist at `C:\Users\Samarth\Documents\trading_agents_blood`;
  sync with `git fetch origin` and fast-forward before working in either clone.

## Next action

Start Slice 1: Market data and indicators.

1. Read `docs/design.md` (sections 5.1, 5.2, 7, and 8) and the Blood 0.0.28 API
   notes at the end of `docs/plans/slice-0-foundation.md`.
2. Inspect the legacy `market/` implementation and its tests read-only. Never
   modify frozen legacy paths, `config.json`, or `state/`, and never inspect
   `trial1` data.
3. Write the Slice 1 implementation plan to
   `docs/plans/slice-1-market-data-indicators.md`. It must cover closed-bar
   `BarSeries`, server-to-UTC clock, indicators/features, structure detectors,
   quote quarantine, CSV/JSON loaders, the market gateway seam, forming-bar
   leak tests, and the F4 RSI fix test.
4. Execute the plan task by task, running the Blood gate before each commit and
   push.

No Slice 1 code or plan exists yet. Do not rebuild Slice 0.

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
