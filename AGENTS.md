# trading_agents_blood

This is a Blood 0.0.28 workspace (`workspace.blood` lists member packages). It is the
Blood rebuild of `trading_agents`; the legacy Python/React repository stays untouched.
OpenCode and Kilo share this project through the handoff ledger.

## Resume protocol

1. Read `docs/agent-handoff.md` before doing anything else and continue from its
   `Next action`.
2. Sync first: run `git fetch origin`, `git status --short`, and
   `git pull --ff-only` when clean and behind. Inspect and preserve uncommitted
   changes as another agent's work.
3. Complete one verified task at a time. Update `docs/agent-handoff.md` in the
   same commit with status, verification, and the exact next action; commit and
   push after every completed task.
4. If pausing mid-task, record the exact partial state and next command in the
   handoff and preserve useful work in a commit. Never overwrite another agent's
   work or force-push.

## Commands

Run from the workspace root:

```powershell
blood pkg lock
blood check
blood lint
blood test
blood build tradingagents_cli.main -o tradingagents.exe
```

## Safety constraints

- No Python, Node, `package.json`, `requirements.txt`, or `node_modules` in this repo.
- Never commit `config.json`, `.env*`, tokens, logs, SQLite files, `.pkl` files, `state/`,
  or `backups/`.
- Live trading is disabled. Funded position size stays `0.00`; funded profile caps only tighten.
- `trial1` is sealed until `2027-01-27 23:59:00` UTC. Never open, read, copy, or inspect
  `state/bt_XAUUSD_trial1.csv`, trial signal caches, trial trades, or trial PnL. Only the
  metadata snapshot in `research/legacy/trial1_registration.json` may be committed.
- Do not modify frozen legacy paths, `config.json`, or `state/` in the legacy repository.
- Keep package capabilities minimal; do not add runtime dependencies or secrets.
