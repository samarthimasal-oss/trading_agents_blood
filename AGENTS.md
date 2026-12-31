# trading_agents_blood

This is a Blood 0.0.28 workspace (`workspace.blood` lists member packages). It is the
Blood rebuild of `trading_agents`; the legacy Python/React repository stays untouched.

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
