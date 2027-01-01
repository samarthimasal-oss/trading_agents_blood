# Agent handoff

Shared continuation ledger for OpenCode and Kilo. It is tracked in Git so work
resumes from the pushed repository state even when a session or usage limit ends
abruptly.

## Current state

- As of: 2027-01-01
- Slices 1-5 complete (market/causality, strategies/weighted consensus/arbiter/replay,
  risk/sizing/governor/funded/guardian/F1-F4/AI veto, broker/execution idempotency
  and reconcile, research validation/CI/multiple-testing/walk-forward). Integration
  test present. Quant package + CLI `quant kelly`/`quant report` + Claude/Kilo
  plugin scaffolding complete. API auth/redaction, forecast baseline, ops watchdog,
  and UI scaffold present as stubs (only version/auth logic so far)
- In progress: Slice 6 API routes, Slice 7 UI pages, Slice 8 ops scheduler/CLI
  wiring; parity matrix rows for remaining legacy test files; provenance/licensing
  notes for adopted ideas
- Branch: `main`
- Last completed commit: `df77379` (quant plugin/CLI)
- Working tree: clean at the last completed task
- Verification: `blood pkg lock` (2 deps), `blood check` ok, `blood lint` (0
  findings), `blood test` (95 passed, 0 failed, 0 refused, 0 cached-at-runtime),
  `blood build tradingagents_cli.main -o tradingagents.exe` ok. Legacy frozen
  paths/config/state unchanged; `trial1` remains sealed.
- Active checkout: `C:\Users\Samarth\Documents\trading_agents_blood`
  (synced to `df77379`). A second clone at
  `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood`
  was fast-forwarded to the same commit; sync either clone before working.

## Next action

Continue Slice 6: HTTP/WebSocket API routes (auth, mutation guards, job queue),
then Slice 7 UI pages, then Slice 8 ops scheduler/CLI wiring. Keep
`blood check`/`blood lint`/`blood test`/`blood build` green before each commit.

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
