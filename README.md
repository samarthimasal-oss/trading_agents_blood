# trading_agents_blood

Blood-native rebuild of `trading_agents`, targeting Blood `0.0.28`.

Status: Slice 0 foundation. The CLI is dry-run/read-only and live trading is disabled.
Funded position size remains `0.00`, and the legacy `trial1` trial stays sealed until
`2027-01-27 23:59:00` UTC.

## Build and test

```powershell
blood pkg lock
blood check
blood lint
blood test
blood build tradingagents_cli.main -o tradingagents.exe
```

## Safety

No Python or Node runtime is used. Secrets, logs, SQLite files, `.pkl` files, `config.json`,
and `state/` are never committed. The legacy repository and its `trial1` data are never
modified or inspected by this repository.
