# Slice 0 parity matrix

Slice 0 ports the foundation slice of the legacy repository. The rows below map
the legacy test files covered by this slice to their Blood disposition.

| Legacy test file | Blood disposition |
|---|---|
| `tests/test_config_schema.py` | ported (Task 2) |
| `tests/test_risk_profile.py` | ported (Task 2) |
| `tests/test_secret_audit.py` | ported (Task 6) |
| `tests/test_state_store.py` | ported with fail-closed/corruption additions (Tasks 4-5) |
| `tests/test_manifest.py` | baseline metadata portion ported (Task 3); full research manifest in Slice 5 |

Remaining legacy test files are added by their owning slices.

## Slices 1-7 parity and adopted-idea provenance

| Area | Blood disposition | Notes |
|---|---|---|
| `market/` BarSeries, indicators, features, structure | ported (Slice 1) | F4 RSI edge cases; closed-bar and forming-bar leak tests |
| `market/` clock, quote quarantine, CSV/JSON loaders | ported + extended (Slice 1) | server-to-UTC, stale/wide/invalid quotes, malformed rows |
| `market/` causality | ported/extended (Slice 2/3) | prefix, gaps, aligned timestamps, future-insertion stability |
| `strategies/` voters, consensus, engines, arbiter | ported + extended (Slice 2) | weighted scores, tie -> Hold, disagreement -> Hold |
| `strategies/` replay, registry, policies | ported/extended (Slice 2) | next-bar fills, lean vs replay policies, promotion states |
| `risk/` sizing, governor, funded, guardian | ported/extended (Slice 3) | funded zero-size rejection, lockout/halt |
| `risk/` F1-F4 fixes | ported as corrected behaviour (Slice 3) | final stop/freezing level, close reconciliation, RSI edges |
| `broker/` protocol, idempotency, unknown | new (Slice 4) | duplicate keys return original ack; unknown never auto-retried |
| `execution/` reconcile/close state | new (Slice 4) | complete only when position confirmed gone |
| `research/` validation, CI, multiple testing, walk-forward | new (Slice 5) | synthetic fixtures only; no `trial1` |
| `api/` auth/login/me, nested errors, security headers, mutation guards, idempotency conflict | ported + extended (Slice 6) | constant-time bearer/X-Dashboard-Token auth, local auth-off mode, legacy error envelope, security headers, explicit degraded `/api/v1/health`; real data routes/WS/job queue pending |
| `ops/` watchdog; `forecast/` baseline; `ui/` scaffold | scaffolded (Slices 6-8) | fail-closed auth, token redaction, deterministic baseline |
| `quant/` Kelly, Sharpe, Sortino, drawdown, PF, IR; CLI `quant kelly`/`quant report` | new (Slice 8) | Blood-native formulas; no Python runtime; plugin invokes the Blood CLI |
| Claude Code/Kilo quant plugin skill/commands | new (Slice 8) | research-only, no live/funded changes, no `trial1` access |

### Adopted ideas (design/provenance, no code copied)

- `TauricResearch/TradingAgents` (Apache-2.0) and arXiv 2412.20138: role
  specialization, bull/bear research, structured communication. Conceptual
  model only; this repo remains pure Blood and does not run LLMs at runtime.
- QuantConnect LEAN (Apache-2.0): streaming event-driven causality, explicit
  fill/cost models, pluggable risk, reconciliation. Adopted as design
  principles; LEAN is not a runtime dependency.
- MQL5 risk-management EAs (MIT): risk-% sizing, daily loss/drawdown/streak
  limits, spread/session filters, BE/trailing/partial management. These inform
  Blood risk invariants and the broker-side EA state machine; MQL5 remains the
  only non-Blood source.
- Backtesting math: standard expectancy, profit factor, drawdown, Sharpe/
  Sortino, walk-forward, and multiple-testing adjustment. Implemented in
  `ta_research` with synthetic fixtures.

### Non-goals / safety

No system guarantees profit in any market. Live trading remains disabled,
funded size stays `0.00`, funded live requires a registered passing trial with
matching Blood code digest, and `trial1` data remains sealed until
`2027-01-27 23:59:00 UTC`. The math spec is
`docs/plans/agent-math-spec.md`.


## Notes

- Slice 0 Blood tests cover config validation/redaction, risk profile
  normalization and funded guards, UTC timeframe/clock rules, baseline and
  `trial1` metadata validation, SQLite migrations and corrupt-database failures,
  atomic JSON state and wrong-shape errors, secret scanning/report redaction,
  migration dry-run skip rules, and CLI argument parsing.
- The secret audit port preserves the legacy exit semantics: any history hit,
  tracked sensitive path, or local log hit makes `audit-secrets` exit `1`; the
  report never echoes matched values.
- Migration planning is dry-run only in Slice 0. It never creates the target and
  skips any path containing `trial1` before the secret, log, `.pkl`, and supported
  format rules.
