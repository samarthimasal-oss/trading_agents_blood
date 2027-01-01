# Agent handoff

Shared continuation ledger for OpenCode and Kilo. It is tracked in Git so work
resumes from the pushed repository state even when a session or usage limit ends
abruptly.

## Current state

- As of: 2027-01-01
- Slice 1 complete; Slice 2 core complete (voters, weighted consensus, engines, arbiter, replay, registry, policies, pipeline); Slice 3 sizing/governor/funded/guardian/F1-F4/AI veto complete; Slice 4 broker/execution idempotency/reconcile complete; Slice 5 validation/CI/multiple-testing/walk-forward complete; integration test added; API auth/redaction, forecast baseline, ops watchdog, UI scaffold complete
- In progress: ops scheduler, API routes, UI pages, full parity matrix completion; quant plugin/CLI/skill scaffolding complete
- Branch: `main`
- Last completed slice commit: `e7ec659` (research integration)
- Working tree: clean at the last completed task
- Verification: `blood pkg lock`, `blood check`, `blood lint` (0 findings), `blood test` (87 passed, 0 failed, 0 refused), `blood build tradingagents_cli.main -o tradingagents.exe`. Legacy frozen paths/config/state are unchanged; `trial1` remains sealed.
- Active checkout: `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood`.
  A second clone may exist at `C:\Users\Samarth\Documents\trading_agents_blood`;
  sync with `git fetch origin` and fast-forward before working in either clone.

## Next action

Start Slice 1: Market data and indicators.

1. Read `docs/plans/agent-math-spec.md` (frozen definitions/gates) and
   `.kilo/plans/research-power-plan.md` (research findings).
2. Continue Slice 6 API routes, Slice 7 UI pages, Slice 8 ops scheduler/CLI
   wiring; keep `blood check`/`blood lint`/`blood test`/`blood build` green
   before each commit.
3. Complete the parity matrix rows for the remaining legacy test files and add
   provenance/licensing notes for adopted open-source ideas.
4. Never modify frozen legacy paths, `config.json`, `state/`, or inspect
   `trial1` data; funded size stays `0.00`; live trading stays disabled.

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
