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
