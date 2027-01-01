# Blood Rebuild Slice 0: Bootstrap and Foundation — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create the separate Blood workspace repository and build the tested foundation every later slice depends on: pinned toolchain, domain config/clock/risk profile, SQLite/JSON state with migrations and fail-closed corrupt-state handling, legacy baseline/trial1 metadata, secret audit, migration dry-run planner, and CLI skeleton.

**Architecture:** A new sibling Blood workspace (`trading_agents_blood`) with `packages/domain` (pure), `packages/state` (bsqlite + atomic JSON), `packages/ops` (secret audit), and `apps/cli` (`tradingagents` executable). The legacy Python/React repo stays untouched; baseline references are static metadata snapshots, not runtime dependencies.

**Tech Stack:** Blood `0.0.28`; first-party packages `bsqlite` (caps `Clock, Fs, Random, Stdio`) and `regex`; Blood `std` (`std.json`, `std.time`, `std.sys`, `std.r#test`); Git/GitHub CLI for repo/commit/push.

**Spec:** `docs/superpowers/specs/2026-12-31-blood-rebuild-design.md`

## Global Constraints

- Pin `toolchain: "0.0.28"` in `workspace.blood`.
- New repo is the sibling directory `C:\Users\Samarth\OneDrive\Documents\Default Project\trading_agents_blood` and GitHub `samarthimasal-oss/trading_agents_blood`; never write into the legacy repo's frozen paths, `config.json`, `state/`, or `trial1` caches.
- No Python, Node, `package.json`, `requirements.txt`, or `node_modules` in the new repo; tests use Blood and plain JSON/CSV fixtures only.
- `trial1` is sealed until `2027-01-27 23:59:00` UTC. Never open or copy `state/bt_XAUUSD_trial1.csv`, trial signal caches, or compute trial PnL. Only metadata snapshots are committed.
- Live trading remains disabled; funded size stays `0.00`; never commit `config.json`, tokens, logs, SQLite files, `.env`, or `state/`.
- Capability lists stay minimal: `ta_domain` pure (`caps: []`), `ta_state` only `Clock/Fs/Random/Stdio`, `ta_ops` adds `Env/Process`, CLI adds only what its commands use.
- Legacy parity baseline is `simplify/agent-filters` at `4d06e185aacc9ddfe6176c746a781cf4265c593f`; `main` at `297602bd68d45b659029fa85636fdd1d25c77557` supplies read-only research history only.
- Blood `std.crypto`/TLS are not used in production paths; secret audit is pattern scanning, not cryptography.

## Review Focus

1. **Config wrong shapes and secret values** — wrong top-level JSON type, invalid ranges, `ema_fast >= ema_slow`, or secrets in config must return aggregated errors and never echo secret values; pinned by Task 2 tests.
2. **Corrupt or legacy SQLite/JSON state** — garbage DB file, malformed/wrong-shape JSON, missing legacy `login` columns must report explicit errors or migrate columns, never empty healthy state; pinned by Tasks 4 and 5 tests.
3. **Trial1/secret paths during migration and audit** — any `trial1` path, token/config file, or `.pkl` must be skipped/flagged, the legacy root must remain untouched, and matched secret values must never be printed; pinned by Tasks 6 and 7 tests.
4. **Atomic JSON write failure** — writing through an unusable parent must fail without creating partial state or replacing existing files; pinned by Task 5 test.
5. **Invalid CLI arguments / unpinned toolchain** — unknown or incomplete commands exit nonzero with usage, and workspace check/test pass with the pinned toolchain and lock; pinned by Tasks 0 and 8 tests.

---

### Task 0: Bootstrap the Blood workspace repository

**Files:**
- Create: `workspace.blood`
- Create: `AGENTS.md`
- Create: `README.md`
- Create: `.gitignore`
- Create: `.gitattributes`
- Create: `packages/domain/package.blood`
- Create: `packages/domain/src/lib.blood`
- Create: `packages/domain/src/lib_tests.blood`

**Interfaces:**
- Consumes: none.
- Produces: workspace members `packages/*` and `apps/*`, toolchain pin `0.0.28`; `ta_domain.version() -> str`.

- [ ] **Step 1: Create the workspace files**

Use `blood new <sibling>/trading_agents_blood --workspace` as the base (it generates only `workspace.blood` and a template `AGENTS.md`; there is no `.git` and no member packages yet), then replace `workspace.blood` with the pinned manifest and replace the template `AGENTS.md` with the project instructions below:

```blood
Workspace {
    members: ["packages/*", "apps/*"]
    toolchain: "0.0.28"
}
```

Create `packages/domain/package.blood`:

```blood
Package {
    name: "ta_domain"
    version: "0.1.0"
    caps: []
    test_caps: [.Env, .Fs]
}
```

Create `packages/domain/src/lib.blood` with only `namespace ta_domain` for now (the version function is added in Step 4). Add `.gitignore` entries for `.blood/`, `*.exe`, `*.dll`, `*.pdb`, `*.o`, `*.obj`, `state/`, `config.json`, `*.log`, `*.sqlite*`, `*.pkl`, `.env*`, `backups/`, `ea_token.txt`, `token.txt`, `dashboard_token.txt`. Write `AGENTS.md` with the workspace commands, safety constraints, and "never inspect trial1" rule. Write initial `README.md` naming the repo, Blood 0.0.28, and dry-run/no-live status.

- [ ] **Step 2: Write the failing smoke test**

Create `packages/domain/src/lib_tests.blood`:

```blood
namespace ta_domain

test "domain package version" {
    assert ta_domain.version() == "0.1.0"
}
```

- [ ] **Step 3: Run the test before implementation**

Run: `blood test -k "domain package version"`
Expected: FAIL because `version` is not yet defined (or compile error naming the missing symbol).

- [ ] **Step 4: Implement `version` and verify**

Add `pub fn version() -> str { "0.1.0" }` in `packages/domain/src/lib.blood`. Run:

```powershell
blood check
blood test
```

Expected: `ok: check`, 1 test passed.

- [ ] **Step 5: Initialize Git and create the GitHub repository**

```powershell
git init
git branch -M main
git add .
git commit -m "chore: bootstrap Blood workspace"
gh repo create samarthimasal-oss/trading_agents_blood --public --source . --remote origin --push
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Expected: remote exists and both hashes match. If the repository already exists from an interrupted run, verify it is the intended empty/new `trading_agents_blood` repo and add the remote instead of recreating it.

---

### Task 1: Domain time, timeframe, side, and UTC helpers

**Files:**
- Create: `packages/domain/src/time.blood`
- Create: `packages/domain/src/time_tests.blood`

**Interfaces:**
- Consumes: `ta_domain.version` package.
- Produces:
  - `@derive(Eq, Show) pub enum Timeframe { M1, M5, M15, M30, H1, H4, D1, W1, MN1 }`
  - `pub fn parse_timeframe(s: str) -> Timeframe fails { std.Malformed }`
  - `pub fn timeframe_label(tf: Timeframe) -> str`
  - `pub fn timeframe_seconds(tf: Timeframe) -> u64`
  - `@derive(Eq, Show) pub enum Side { Buy, Sell }`
  - `pub fn parse_utc(s: str) -> std.time.Timestamp fails { std.Malformed }`
  - `pub fn format_utc(ts: std.time.Timestamp) -> str`
  - `pub fn is_at_or_after(now: std.time.Timestamp, boundary: std.time.Timestamp) -> bool`

- [ ] **Step 1: Write failing tests**

Create `packages/domain/src/time_tests.blood`:

```blood
namespace ta_domain

test "timeframes parse and map to seconds" {
    assert ta_domain.parse_timeframe("M15") == .M15
    assert ta_domain.timeframe_label(.M15) == "M15"
    assert ta_domain.timeframe_seconds(.M1) == 60
    assert ta_domain.timeframe_seconds(.M15) == 900
    assert ta_domain.timeframe_seconds(.H1) == 3600
    assert ta_domain.timeframe_seconds(.D1) == 86400
}

test "invalid timeframe fails" {
    try {
        let _ = ta_domain.parse_timeframe("M7")?
        assert false
    } catch {
        e => { assert e == std.Malformed { at: 0 } }
    }
}

test "trial1 cutoff parses in UTC and boundary is inclusive" {
    let cutoff = ta_domain.parse_utc("2027-01-27 23:59:00")?
    let before = ta_domain.parse_utc("2027-01-27T23:58:59Z")?
    let after = ta_domain.parse_utc("2027-01-27T23:59:00Z")?
    assert ta_domain.format_utc(cutoff) == "2027-01-27T23:59:00Z"
    assert !ta_domain.is_at_or_after(before, cutoff)
    assert ta_domain.is_at_or_after(after, cutoff)
}

test "invalid UTC text fails" {
    try {
        let _ = ta_domain.parse_utc("not-a-date")?
        assert false
    } catch {
        e => { assert e == std.Malformed { at: 0 } }
    }
}

test "non-UTC offsets are rejected" {
    try {
        let _ = ta_domain.parse_utc("2027-01-27T23:59:00+02:00")?
        assert false
    } catch {
        e => { assert e == std.Malformed { at: 0 } }
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "timeframe"`
Expected: FAIL with missing `parse_timeframe`/`parse_utc` symbols.

- [ ] **Step 3: Implement the domain time module**

Implement in `packages/domain/src/time.blood` using `std.time.parse_rfc3339` and `std.time.format_rfc3339`. `parse_utc` accepts both RFC3339 (`2027-01-27T23:59:00Z`) and the legacy form (`2027-01-27 23:59:00`) by normalizing the date/time separator space to `T` and appending `Z` when no zone is present. Reject non-UTC offsets (for example `+02:00`) rather than silently converting them; only a trailing `Z` (or no zone, which gets `Z`) is accepted. Catch `parse_rfc3339` failures and re-fail with `std.Malformed { at: 0 }` so callers and tests see a stable error (`std.Malformed` is a struct with `at: u64`, not a unit struct, and `is` cannot test it — compare with `== std.Malformed { at: 0 }`). `timeframe_seconds` returns 60, 300, 900, 1800, 3600, 14400, 86400, 604800, 2592000 for the nine timeframes.

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "timeframe"` and `blood test -k "UTC"` and `blood test -k "cutoff"`.
Expected: all pass.

- [ ] **Step 5: Commit**

```powershell
git add packages/domain
git commit -m "feat(domain): add timeframes and UTC clock helpers"
```

---

### Task 2: Config schema, funded risk profile, and redacted summary

**Files:**
- Create: `config.example.json` (copy verbatim from the legacy baseline worktree)
- Create: `packages/domain/src/config.blood`
- Create: `packages/domain/src/risk_profile.blood`
- Create: `packages/domain/src/config_tests.blood`
- Create: `packages/domain/src/risk_profile_tests.blood`

**Interfaces:**
- Consumes: `ta_domain.Timeframe`, `ta_domain.parse_timeframe`.
- Produces:
  - `@derive(Eq, Show) pub enum RiskProfile { Standard, Funded }`
  - `@derive(Eq, Show) pub struct ConfigErrors { pub messages: Vec<str> }`
  - `@derive(Eq, Show) pub struct FundedCaps { pub risk_percent_per_trade: f64, pub max_notional_leverage_per_position: f64, pub max_positions: u64, pub max_open_same_symbol: u64, pub max_daily_loss_percent: f64, pub max_equity_drawdown_percent: f64 }`
  - `pub struct Config { pub mt5: Mt5Config, pub trading: TradingConfig, pub agents: AgentsConfig, pub risk: RiskConfig, pub strategies: StrategiesConfig, pub backtest: BacktestConfig, pub ea: EaConfig, pub logging: LoggingConfig, pub kronos: KronosConfig, pub news: NewsConfig, pub telegram: TelegramConfig, pub ai: AiConfig }`
  - `pub fn parse_config(text: str) -> Config fails { ConfigErrors }`
  - `pub fn apply_profile(risk: RiskConfig, profile: Option<RiskProfile>) -> RiskConfig`
  - `pub fn normalize_profile(value: str) -> RiskProfile fails { std.Malformed }`
  - `pub fn is_funded(cfg: Config) -> bool`
  - `pub fn redacted_summary(cfg: Config) -> str`
  - `pub fn default_risk_config() -> RiskConfig`
  - `pub fn funded_caps() -> FundedCaps`

`Config` sections mirror every validated key in legacy `core/config_schema.py`; optional sections default to empty/safe defaults (`kronos`, `news`, `telegram`, `ea`, `ai`). `parse_config` must validate the exact ranges from that file, aggregate all errors, accept unknown top-level keys, and apply the funded profile automatically.

- [ ] **Step 1: Write failing config tests**

Create `packages/domain/src/config_tests.blood`:

```blood
namespace ta_domain

test "example config validates" {
    provide { std.sys.Host } {
        let text = std.sys.Fs.read_text("config.example.json")?
        let cfg = ta_domain.parse_config(text)?
        assert cfg.trading.symbol == "XAUUSD"
        assert cfg.trading.timeframe == .M15
        assert cfg.ea.allow_live == false
        assert cfg.risk.profile == .Standard
    }
}

test "top-level non-object returns exact error" {
    try {
        let _ = ta_domain.parse_config("[]")?
        assert false
    } catch {
        e => {
            assert e.messages.len() == 1
            assert e.messages[0] == "top level: config must be a JSON object"
        }
    }
}

test "errors are aggregated" {
    try {
        let _ = ta_domain.parse_config("{}")?
        assert false
    } catch {
        e => { assert e.messages.len() >= 3 }
    }
}

test "funded profile tightens only downward and re-enables disabled guards" {
    let base = ta_domain.RiskConfig {
        profile: .Funded
        risk_percent_per_trade: 1.0
        max_notional_leverage_per_position: 3.0
        max_positions: 10
        max_open_same_symbol: 5
        max_daily_loss_percent: 0.0
        max_equity_drawdown_percent: 20.0
        ..ta_domain.default_risk_config()
    }
    let r = ta_domain.apply_profile(base, .None)
    assert r.risk_percent_per_trade == 0.25
    assert r.max_notional_leverage_per_position == 1.0
    assert r.max_positions == 2
    assert r.max_open_same_symbol == 1
    assert r.max_daily_loss_percent == 2.0
    assert r.max_equity_drawdown_percent == 5.0
}

test "stricter funded values are preserved" {
    let base = ta_domain.RiskConfig {
        profile: .Funded
        risk_percent_per_trade: 0.10
        max_positions: 1
        ..ta_domain.default_risk_config()
    }
    let r = ta_domain.apply_profile(base, .None)
    assert r.risk_percent_per_trade == 0.10
    assert r.max_positions == 1
}

test "redacted summary never echoes credentials" {
    provide { std.sys.Host } {
        let base = std.sys.Fs.read_text("config.example.json")?
        let text = base
            .replace("\"password\": \"\"", "\"password\": \"super-secret-value\"")
            .replace("PASTE_BOTFATHER_TOKEN_HERE", "tg-secret-token")
        let cfg = ta_domain.parse_config(text)?
        let summary = ta_domain.redacted_summary(cfg)
        assert !summary.contains("super-secret-value")
        assert !summary.contains("tg-secret-token")
        assert summary.contains("standard")
    }
}
```

Create `packages/domain/src/risk_profile_tests.blood`:

```blood
namespace ta_domain

test "profile normalization" {
    assert ta_domain.normalize_profile("standard") == .Standard
    assert ta_domain.normalize_profile(" FUNDED ") == .Funded
    try {
        let _ = ta_domain.normalize_profile("aggressive")?
        assert false
    } catch {
        e => { assert e == std.Malformed { at: 0 } }
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "config"` and `blood test -k "profile"`.
Expected: FAIL with missing config/profile symbols.

- [ ] **Step 3: Implement config and risk profile**

Copy `config.example.json` from the legacy baseline worktree unchanged. Define `Config`/`RiskConfig`/section structs mirroring every validated key in `core/config_schema.py` and `config.example.json`; `normalize_profile` trims/lowercases and defaults empty/`None` to `Standard`, and unknown profiles fail `std.Malformed { at: 0 }`. Implement manual JSON validation with `std.json.Cursor` so unknown top-level keys are skipped, wrong shapes produce readable paths, and every error is collected before returning `ConfigErrors` (do not use a returned `Cursor` — it borrows its byte buffer; validate within the function). Error messages must never echo field values or credentials. `apply_profile(risk, profile)` uses the explicit `profile` when present and otherwise `risk.profile`; apply funded caps after validation (same six caps and `0/None` re-enable rules as legacy `core/risk_profile.py`, funded only tightens). `redacted_summary` includes only profile/effective limits, symbols/timeframe, EA host/port/allow_live, and logging paths; it never prints `mt5.password`, `telegram.bot_token`, or token-file contents.

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "config"`, `blood test -k "profile"`, `blood test -k "redacted"`.
Expected: all pass. Also run `blood check` and `blood lint`.

- [ ] **Step 5: Commit**

```powershell
git add config.example.json packages/domain
git commit -m "feat(domain): validate config and funded risk profile"
```

---

### Task 3: Legacy baseline manifest and trial1 metadata snapshot

**Files:**
- Create: `docs/legacy_baseline.json`
- Create: `research/legacy/trial1_registration.json`
- Create: `packages/domain/src/legacy_metadata.blood`
- Create: `packages/domain/src/legacy_metadata_tests.blood`

**Interfaces:**
- Consumes: `ta_domain.parse_utc`.
- Produces:
  - `@derive(std.Json) pub struct BaselineManifest { pub schema: u64, pub branch: str, pub commit: str, pub main_research_commit: str, pub files: Vec<BaselineFile> }`
  - `@derive(std.Json) pub struct BaselineFile { pub path: str, pub sha256: str }`
  - `@derive(std.Json) pub struct Trial1Costs { pub spread_points: f64, pub slippage_points: f64, pub commission_per_lot_round_turn: f64, pub start_equity: f64 }`
  - `@derive(std.Json) pub struct Trial1AgentOverrides { pub atr_tp_mult: f64 }`
  - `@derive(std.Json) pub struct Trial1RiskOverrides { pub trading_hours_utc: Vec<f64> }`
  - `@derive(std.Json) pub struct Trial1Overrides { pub agents: Trial1AgentOverrides, pub risk: Trial1RiskOverrides }`
  - `@derive(std.Json) pub struct Trial1Registration { pub trial_id: str, pub family: str, pub hypothesis: str, pub symbol: str, pub timeframe: str, pub cache_tag: str, pub cutoff_utc: str, pub earliest_evaluation_utc: str, pub registered_code_digest: str, pub min_trades: u64, pub expectancy_r_gt: f64, pub beats_baseline_expectancy_r: bool, pub min_profit_factor: f64, pub max_drawdown_lt_baseline: bool, pub bootstrap_ci_lower_gt: f64, pub bootstrap_resamples: u64, pub bootstrap_block_size: u64, pub seed: u64, pub tick_spread_sensitivity_expectancy_r_gt: f64, pub costs: Trial1Costs, pub baseline_overrides: Trial1Overrides, pub candidate_overrides: Trial1Overrides, pub candidate_sessions: Vec<str> }`
  - `pub fn parse_baseline_manifest(text: str) -> BaselineManifest fails { std.json.Bad }`
  - `pub fn parse_trial1_registration(text: str) -> Trial1Registration fails { std.json.Bad }`

- [ ] **Step 1: Write failing metadata tests**

Create `packages/domain/src/legacy_metadata_tests.blood`:

```blood
namespace ta_domain

test "baseline manifest pins branch and commit" {
    provide { std.sys.Host } {
        let text = std.sys.Fs.read_text("docs/legacy_baseline.json")?
        let m = ta_domain.parse_baseline_manifest(text)?
        assert m.schema == 1
        assert m.branch == "simplify/agent-filters"
        assert m.commit == "4d06e185aacc9ddfe6176c746a781cf4265c593f"
        assert m.main_research_commit == "297602bd68d45b659029fa85636fdd1d25c77557"
        assert m.files.len() > 0
    }
}

test "trial1 registration is metadata only and pinned" {
    provide { std.sys.Host } {
        let text = std.sys.Fs.read_text("research/legacy/trial1_registration.json")?
        let r = ta_domain.parse_trial1_registration(text)?
        assert r.trial_id.starts_with("2026-12-16-legacy-london-tp4")
        assert r.symbol == "XAUUSD"
        assert r.timeframe == "M15"
        assert r.cache_tag == "trial1"
        assert r.cutoff_utc == "2026-12-16 23:59:00"
        assert r.earliest_evaluation_utc == "2027-01-27 23:59:00"
        assert r.registered_code_digest == "af9e062a9b4bdf328e1a0d2ea599f3b57191e685387ff175b06d10343289bc04"
        assert r.min_trades == 100
        assert r.expectancy_r_gt == 0.0
        assert r.beats_baseline_expectancy_r
        assert r.min_profit_factor == 1.10
        assert r.max_drawdown_lt_baseline
        assert r.bootstrap_ci_lower_gt == -0.05
        assert r.bootstrap_resamples == 5000
        assert r.bootstrap_block_size == 1
        assert r.seed == 42
        assert r.tick_spread_sensitivity_expectancy_r_gt == 0.0
        assert r.costs.spread_points == 20.0
        assert r.candidate_overrides.agents.atr_tp_mult == 4.0
        assert !text.contains("\"trades\"")
        assert !text.contains("\"pnl\"")
        assert !text.contains("\"bars\"")
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "baseline manifest"` and `blood test -k "trial1 registration"`.
Expected: FAIL because files/functions are missing.

- [ ] **Step 3: Create the static metadata and parsers**

Generate `docs/legacy_baseline.json` from the legacy commit `4d06e185aacc9ddfe6176c746a781cf4265c593f` without touching the legacy worktree: extract that commit's baseline source tree (`agents`, `core`, `execution`, `market`, `research`, `strategies`, `api`, `leanboard`, `web/src`, `scripts`, `mql5`, plus root `config.example.json`, `main.py`, `runner.py`, `dashboard.py`, `backtest.py`, `selftest.py`) with `git archive 4d06e185aacc9ddfe6176c746a781cf4265c593f -- <paths> | tar -x -C <temp>` into a temp directory, then hash the extracted files with `Get-FileHash -Algorithm SHA256`. Sort paths, store paths with `/`, and never include `state/`, `config.json`, secrets, or `trial1` caches.

Create `research/legacy/trial1_registration.json` with metadata copied from the legacy `scripts/legacy_london_tp4.py` constants and the allow-listed registry row: trial id (`2026-12-16-legacy-london-tp4-on-xauusd-m15-restricting-legacy-consens`), family (`legacy_london_tp4`), exact hypothesis, symbol, timeframe, cache tag, cutoff, earliest evaluation, registered code digest, gates, costs, baseline/candidate overrides, and candidate sessions. Map the snapshot keys to the struct names in the Interfaces block: `min_trades` = legacy `MIN_TRADES` (100), `min_profit_factor` = legacy `MIN_PROFIT_FACTOR` (1.10), `seed` = legacy `SEED` (42); costs use the legacy `PREREGISTRATION["costs"]` keys (`spread_points` 20.0, `slippage_points` 2.0, `commission_per_lot_round_turn` 7.0, `start_equity` 100000.0); overrides use `{"agents":{"atr_tp_mult":...},"risk":{"trading_hours_utc":[...]}}` (baseline 3.0/[0,24], candidate 4.0/[7,16]); `candidate_sessions` is `["london","overlap"]`. Include no bars/signals/trades/PnL/cache file contents. Implement the two decoders in `packages/domain/src/legacy_metadata.blood` with `std.json.decode` (verified: `@derive(std.Json)` handles nested structs, `Vec<str>`, bool/f64/u64).

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "baseline"` and `blood test -k "trial1"`.
Expected: all pass. Inspect `research/legacy/trial1_registration.json` and confirm no forbidden keys.

- [ ] **Step 5: Commit**

```powershell
git add docs/legacy_baseline.json research/legacy packages/domain
git commit -m "feat(domain): pin legacy baseline and trial1 metadata"
```

---

### Task 4: SQLite journal/control stores with migrations and fail-closed health

**Files:**
- Create: `packages/state/package.blood`
- Create: `packages/state/src/schema.blood`
- Create: `packages/state/src/store.blood`
- Create: `packages/state/src/store_tests.blood`

**Interfaces:**
- Consumes: `bsqlite` package; `ta_domain`.
- Produces:
  - `pub enum StateError { Open { path: str, detail: str }, Query { detail: str }, Migration { version: u64, detail: str } }`
  - `pub linear struct JournalStore { db: bsqlite.Database, path: str }`
  - `pub linear struct ControlStore { db: bsqlite.Database, path: str }`
  - `pub fn journal_path(root: str) -> str` → `<root>/state/agents.sqlite`
  - `pub fn control_path(root: str) -> str` → `<root>/state/dashboard.sqlite`
  - `pub fn open_journal(path: str) -> JournalStore needs { std.sys.Fs } fails { StateError }`
  - `pub fn close_journal(move store: JournalStore) needs { std.sys.Fs }`
  - `pub fn open_control(path: str) -> ControlStore needs { std.sys.Fs } fails { StateError }`
  - `pub fn close_control(move store: ControlStore) needs { std.sys.Fs }`
  - `pub fn journal_schema_version(mut store: JournalStore) -> u64 needs { std.sys.Fs } fails { StateError }`
  - `pub fn control_schema_version(mut store: ControlStore) -> u64 needs { std.sys.Fs } fails { StateError }`
  - `pub fn journal_tables(mut store: JournalStore) -> Vec<str> needs { std.sys.Fs } fails { StateError }`
  - `pub fn control_tables(mut store: ControlStore) -> Vec<str> needs { std.sys.Fs } fails { StateError }`
  - `pub fn journal_columns(mut store: JournalStore, table: str) -> Vec<str> needs { std.sys.Fs } fails { StateError }`
  - `pub fn journal_journal_mode(mut store: JournalStore) -> str needs { std.sys.Fs } fails { StateError }`

Schema mirrors legacy `core/state_store.py` (`decisions`, `events`, `evaluations`, `fills`, `equity_log`, `guardian_state`, `trades` and indexes) and `api/repository.py` (`audit`, `idempotency`, `backtest_jobs`, `idx_audit_ts`), plus `schema_migrations(version, name, applied_at)`. Migration 1 creates tables/indexes; migration 2 adds `login` to `equity_log`/`guardian_state` when missing. Fresh journal schema version = 2; fresh control schema version = 1. Open enables WAL and fails closed on unreadable/corrupt files.

- [ ] **Step 1: Write failing store tests**

Create `packages/state/src/store_tests.blood`:

```blood
namespace ta_state

fn seed_legacy_journal(path: str) needs { std.sys.Fs } fails { bsqlite.Error } {
    let db = bsqlite.Database.open_rw(path)?
    defer bsqlite.Database.close(move db)
    let _ = db.exec("CREATE TABLE equity_log (ts REAL, equity REAL, balance REAL, margin REAL, floating REAL)")?
    let _ = db.exec("CREATE TABLE guardian_state (id INTEGER PRIMARY KEY, day TEXT)")?
}

test "journal schema creates expected tables and version" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-journal")?
        defer std.test.TempDir.close_quiet(move tmp)
        let path = tmp.join("agents.sqlite")?
        let store = ta_state.open_journal(path)?
        defer ta_state.close_journal(move store)
        assert ta_state.journal_schema_version(mut store)? == 2
        let tables = ta_state.journal_tables(mut store)?
        assert tables.contains("decisions")
        assert tables.contains("trades")
        assert tables.contains("schema_migrations")
    }
}

test "control schema creates audit/idempotency/jobs" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-control")?
        defer std.test.TempDir.close_quiet(move tmp)
        let store = ta_state.open_control(tmp.join("dashboard.sqlite")?)?
        defer ta_state.close_control(move store)
        assert ta_state.control_schema_version(mut store)? == 1
        let tables = ta_state.control_tables(mut store)?
        assert tables.contains("audit")
        assert tables.contains("idempotency")
        assert tables.contains("backtest_jobs")
    }
}

test "legacy database missing login columns migrates" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-legacy-db")?
        defer std.test.TempDir.close_quiet(move tmp)
        let path = tmp.join("agents.sqlite")?
        ta_state.seed_legacy_journal(path)?
        let store = ta_state.open_journal(path)?
        defer ta_state.close_journal(move store)
        assert ta_state.journal_columns(mut store, "equity_log")?.contains("login")
        assert ta_state.journal_columns(mut store, "guardian_state")?.contains("login")
    }
}

test "corrupt database fails closed" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-corrupt-db")?
        defer std.test.TempDir.close_quiet(move tmp)
        let path = tmp.join("agents.sqlite")?
        std.sys.write_text(path, "not a sqlite database")?
        match try { ta_state.open_journal(path)? } {
            .Ok(store) => {
                ta_state.close_journal(store)
                assert false
            }
            .Err(e) => { assert e is StateError.Open }
        }
    }
}

test "journal enables WAL" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-wal")?
        defer std.test.TempDir.close_quiet(move tmp)
        let store = ta_state.open_journal(tmp.join("agents.sqlite")?)?
        defer ta_state.close_journal(move store)
        assert ta_state.journal_journal_mode(mut store)? == "wal"
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "journal schema"` and `blood test -k "corrupt database"`.
Expected: FAIL with missing `ta_state` package/symbols.

- [ ] **Step 3: Implement the state package**

Create `packages/state/package.blood` with `name: "ta_state"`, `caps: [.Clock, .Fs, .Random, .Stdio]`, `test_caps: [.Env, .Fs]`, deps `ta_domain` (`.Path { path: "../domain" }`) and `bsqlite` (`source: .Blood, caps: [.Clock, .Fs, .Random, .Stdio]`). Implement schema SQL constants in `schema.blood`, copying column definitions and indexes verbatim from legacy `core/state_store.py` `_SCHEMA` and `api/repository.py` `_SCHEMA`, plus `schema_migrations(version INTEGER PRIMARY KEY, name TEXT NOT NULL, applied_at REAL NOT NULL)`. Implement open/migrate/health in `store.blood`. Use `bsqlite.Database.open_rw` (read-write; `Database.open` is read-only), set `Database.set_busy_timeout` to a finite duration, execute `PRAGMA journal_mode=WAL` and multi-statement DDL with `exec` (verified: `exec` accepts multiple statements), and wrap all bsqlite errors in `StateError` with `path.clone()` and `bsqlite.error_text(e)`; never map open/query failures to empty healthy state. Store `path.clone()` in the linear store and consume the store in close by destructuring `let JournalStore { db, path: _ } = store` then `bsqlite.Database.close(move db)`. Use `bsqlite.Database.query` for table/column/version/mode reads (`PRAGMA table_info(<table>)` column name is at index 1; `PRAGMA journal_mode` cell 0 is text; `MAX(version)` is integer). Record migration rows with `applied_at` from `std.sys.Clock.wall().ns.to_f64() / 1_000_000_000.0`; run a read query during open so a corrupt file fails at open rather than later. Use `let` (not `let mut`) for locals and clone `str` when moving into structs/errors.

- [ ] **Step 4: Run tests and lock packages**

Run: `blood pkg lock`, `blood test -k "schema"`, `blood test -k "migrates"`, `blood test -k "corrupt"`, `blood test -k "WAL"`.
Expected: all pass; `package.lock` exists.

- [ ] **Step 5: Commit**

```powershell
git add packages/state package.lock
git commit -m "feat(state): add SQLite stores with migrations"
```

---

### Task 5: Atomic JSON state with corrupt-state reporting

**Files:**
- Create: `packages/state/src/json_state.blood`
- Create: `packages/state/src/json_state_tests.blood`

**Interfaces:**
- Consumes: `ta_state` package; `std.json.Cursor`, `std.sys.Fs`.
- Produces:
  - `pub enum JsonStateError { Missing { path: str }, Unreadable { path: str, detail: str }, Malformed { path: str, detail: str }, WrongShape { path: str, expected: str } }`
  - `pub fn read_object_text(path: str) -> str needs { std.sys.Fs } fails { JsonStateError }`
  - `pub fn write_text_atomic(path: str, text: str) needs { std.sys.Fs } fails { std.sys.IoError }`
  - `pub fn is_single_json_object(text: str) -> bool fails { std.json.Bad }` (true only for exactly one top-level JSON object and no trailing document; internal helper, never returns a borrowed `Cursor`)

- [ ] **Step 1: Write failing JSON-state tests**

Create `packages/state/src/json_state_tests.blood`:

```blood
namespace ta_state

test "missing JSON state is explicit" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-json-missing")?
        defer std.test.TempDir.close_quiet(move tmp)
        try {
            let _ = ta_state.read_object_text(tmp.join("missing.json")?)?
            assert false
        } catch {
            e => { assert e is JsonStateError.Missing }
        }
    }
}

test "malformed JSON state is explicit" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-json-bad")?
        defer std.test.TempDir.close_quiet(move tmp)
        let p = tmp.join("bad.json")?
        std.sys.write_text(p, "{broken")?
        try {
            let _ = ta_state.read_object_text(p)?
            assert false
        } catch {
            e => { assert e is JsonStateError.Malformed }
        }
    }
}

test "non-object JSON state is wrong shape" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-json-shape")?
        defer std.test.TempDir.close_quiet(move tmp)
        let p = tmp.join("array.json")?
        std.sys.write_text(p, "[]")?
        try {
            let _ = ta_state.read_object_text(p)?
            assert false
        } catch {
            e => { assert e is JsonStateError.WrongShape }
        }
        let trailing = tmp.join("trailing.json")?
        std.sys.write_text(trailing, "{} {}")?
        let r = try { ta_state.read_object_text(trailing)? }
        assert r.is_err()
    }
}

test "atomic write creates parent and reads back" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-json-write")?
        defer std.test.TempDir.close_quiet(move tmp)
        let p = tmp.join("nested/state.json")?
        ta_state.write_text_atomic(p, "{\"ok\":true}")?
        assert ta_state.read_object_text(p)? == "{\"ok\":true}"
    }
}

test "write through unusable parent fails without partial state" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-json-fail")?
        defer std.test.TempDir.close_quiet(move tmp)
        let blocked = tmp.join("blocked")?
        std.sys.write_text(blocked, "file")?
        let child = tmp.join("blocked/child.json")?
        let r = try { ta_state.write_text_atomic(child, "{}")? }
        assert r.is_err()
        assert !std.sys.Fs.exists(child)?
        assert std.sys.Fs.read_text(blocked)? == "file"
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "JSON state"` and `blood test -k "atomic write"`.
Expected: FAIL with missing functions.

- [ ] **Step 3: Implement JSON state helpers**

In `packages/state/src/json_state.blood`, check existence first (`std.sys.Fs.exists` itself fails `std.sys.IoError` — use `?` or map the failure to `Unreadable`) and return `Missing` when false; read text and map both I/O and UTF-8 read failures (`read_text` fails with two error types, so use `try`/`catch` or a `match` around a single-typed wrapper rather than `try { read_text? }`) to `Unreadable`; validate with `std.json.Cursor` inside `is_single_json_object` (create the byte buffer and cursor as locals so no borrowed view escapes) and map `std.json.Bad` to `Malformed`; require top-level `std.json.Kind.Object`, exactly one document, and no trailing document, otherwise `WrongShape`. `write_text_atomic` gets the parent with `std.path.parent_view(path)` and calls `std.sys.Fs.make_dir_all` only when it is `.Some(p)` with `p.len() > 0`, then calls `std.sys.Fs.write_atomic(path, std.bytes.of_str(text))`.

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "JSON state"`, `blood test -k "atomic write"`, `blood check`, `blood lint`.
Expected: all pass.

- [ ] **Step 5: Commit**

```powershell
git add packages/state
git commit -m "feat(state): add atomic JSON state and corrupt-state errors"
```

---

### Task 6: Secret audit port

**Files:**
- Create: `packages/ops/package.blood`
- Create: `packages/ops/src/secret_audit.blood`
- Create: `packages/ops/src/secret_audit_tests.blood`

**Interfaces:**
- Consumes: `regex` package only.
- Produces:
  - `@derive(Eq, Show) pub struct SecretHit { pub commit: str, pub pattern: str }`
  - `@derive(Eq, Show) pub struct LogHit { pub file: str, pub pattern: str }`
  - `@derive(Eq, Show) pub struct AuditReport { pub commits_scanned: u64, pub tracked_files: u64, pub history_hits: Vec<SecretHit>, pub tracked_sensitive: Vec<str>, pub local_logs_scanned: u64, pub log_hits: Vec<LogHit>, pub log_files: Vec<str> }`
  - `pub fn scan_text(text: str) -> Vec<str>`
  - `pub fn scan_diff(text: str) -> Vec<SecretHit>`
  - `pub fn sensitive_tracked(paths: Vec<str>) -> Vec<str>`
  - `pub fn local_logs(root: str) -> Vec<str> needs { std.sys.Fs } fails { std.sys.IoError }`
  - `pub fn audit_repo(root: str) -> AuditReport needs { std.sys.Fs, std.sys.Process } fails { std.sys.IoError }`
  - `pub fn render_report(report: AuditReport) -> str`

Patterns match legacy `scripts/audit_secrets.py` exactly: `google_api_key`, `openai_key`, `stripe_live_key`, `telegram_bot_token`, `aws_access_key`, `github_token`, `private_key`. Sensitive tracked paths match legacy exact names, prefixes, suffixes, and `config.json.bak*`/`.env.*`. `render_report` prints only counts, commit prefixes, pattern names, and paths—never matched values.

- [ ] **Step 1: Write failing audit tests**

Create `packages/ops/src/secret_audit_tests.blood`:

```blood
namespace ta_ops

test "scan_text returns pattern names only" {
    let fake = std.text.join(["AIza", "12345678901234567890123456789012345"], "")
    let names = ta_ops.scan_text("key = ${fake}")
    assert names.contains("google_api_key")
    assert names.len() == 1
}

test "scan_diff ignores removed lines and file headers" {
    let fake = std.text.join(["sk-", "abcdefghijklmnopqrstuvwxyz"], "")
    let removed = std.text.join(["commit abc123\n--- a/x\n+++ b/x\n-old ", fake, "\n+new line\n"], "")
    assert ta_ops.scan_diff(removed).len() == 0
    let added = std.text.join(["commit abc123\n+token ", fake, "\n"], "")
    let hit = ta_ops.scan_diff(added)
    assert hit.len() == 1
    assert hit[0].commit == "abc123"
    assert hit[0].pattern == "openai_key"
}

test "sensitive tracked paths are detected" {
    let found = ta_ops.sensitive_tracked(["src/main.blood", "config.json", "state/x.json", "a.env", ".env", "x.sqlite", "x.pkl", "backups/x", "config.json.bak2", ".env.local", "notes.md"])
    assert found.contains("config.json")
    assert found.contains("state/x.json")
    assert found.contains("a.env")
    assert found.contains(".env")
    assert found.contains("x.sqlite")
    assert found.contains("x.pkl")
    assert found.contains("backups/x")
    assert found.contains("config.json.bak2")
    assert found.contains(".env.local")
    assert !found.contains("src/main.blood")
}

test "rendered report never echoes matched secret" {
    let fake = std.text.join(["sk-", "abcdefghijklmnopqrstuvwxyz"], "")
    let report = ta_ops.AuditReport {
        commits_scanned: 1
        tracked_files: 1
        history_hits: [ta_ops.SecretHit { commit: "abc123", pattern: "openai_key" }]
        tracked_sensitive: []
        local_logs_scanned: 0
        log_hits: []
        log_files: []
    }
    let out = ta_ops.render_report(report)
    assert out.contains("openai_key")
    assert !out.contains(fake)
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "scan_text"` and `blood test -k "sensitive tracked"`.
Expected: FAIL because `ta_ops` package is missing.

- [ ] **Step 3: Implement secret audit**

Create `packages/ops/package.blood` with `name: "ta_ops"`, `caps: [.Env, .Fs, .Process]`, deps `regex` (`.Blood`) only. Implement the seven regexes in `secret_audit.blood` using the exact legacy patterns (write `\\b` in Blood string literals for regex word boundaries; `regex.Matcher.compile(pattern, regex.CompileOptions {})` fails `regex.Refused`, and `regex.is_match(matcher, text)` tests a match; fixed valid patterns compile, so `scan_text`/`scan_diff` do not fail and skip an unexpected compile failure). Implement `scan_text` returning pattern names in legacy order; implement `scan_diff` with `std.text.lines`, tracking the latest line starting with `"commit "` and taking the next whitespace token truncated to its first 12 characters (slice `[0..12]` when longer; Blood has no `as` cast and no `+` string concat — use `std.text.join`/interpolation), and scanning only added lines that start with `"+"` and do not start with `"+++"`. Implement `sensitive_tracked` by normalizing `\` to `/`, checking root-relative `path`/basename against exact names (`config.json`, `ea_token.txt`, `token.txt`, `dashboard_token.txt`), root prefixes `state/` and `backups/`, basename prefixes `config.json.bak` and `.env.`, and suffixes `.env`, `.log`, `.sqlite`, `.sqlite3`, `.pkl`; return sorted unique matches. Implement `local_logs` walking `root` with `std.sys.Fs.list` (`DirEntry` has `name`, `kind: std.sys.FileKind` with `.Dir`/`.File`/`.Symlink`/`.Other`, and `hidden`), skipping directories named `.git`, `node_modules`, `vendors`, `__pycache__`, collecting files whose name ends with `.log`, and sorting the result. Implement `audit_repo` using `std.sys.argv_command(["git", "-C", root, ...])`; first run `git -C root rev-list --all --count` and parse the trimmed stdout with `std.text.parse_u64`; if the count is 0, return zero commits and no history hits without running `git log -p`; otherwise run `git -C root log -p --all -- .` and `scan_diff` it. Run `git -C root ls-files` and split lines (ignore empty lines) for `sensitive_tracked`. Run `local_logs(root)` and for each log skip files whose `std.sys.Fs.stat(path)?.len` exceeds `10 * 1024 * 1024`, otherwise read text and append one `LogHit` per pattern returned by `scan_text`. `std.sys.Process.run` fails with `std.sys.IoError` or `std.sys.Nonzero`; catch both and fail `std.sys.IoError { kind: std.sys.IoKind.Other { code: 1 }, path: root.clone() }` (fail closed). Map `read_text`'s `std.Malformed` to `std.sys.IoError` as well. `render_report` mirrors legacy output: `scanned <commits> commits and <tracked_files> tracked files`, history hits section (`credential-pattern hits in git history: <n>`, then two-space-indented `<commit>  <pattern>` lines), tracked sensitive section (`tracked sensitive files: <n>`, indented paths), `local logs scanned: <n>`, and log hits section (`credential-pattern hits in logs: <n>`, indented `<file>  <pattern>`), never matched values.

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "scan"`, `blood test -k "sensitive"`, `blood test -k "rendered report"`, `blood check`, `blood lint`.
Expected: all pass.

- [ ] **Step 5: Commit**

```powershell
git add packages/ops package.lock
git commit -m "feat(ops): port secret audit scanner"
```

---

### Task 7: Legacy migration dry-run planner

**Files:**
- Create: `packages/state/src/migrate.blood`
- Create: `packages/state/src/migrate_tests.blood`

**Interfaces:**
- Consumes: `ta_state` package.
- Produces:
  - `pub enum ImportKind { Sqlite, JsonState, BarCsv }`
  - `pub enum ImportDecision { Plan { source: str, target: str, kind: ImportKind }, Skip { source: str, reason: str } }`
  - `pub struct MigrationPlan { pub entries: Vec<ImportDecision> }`
  - `pub fn plan_migration(legacy_root: str, blood_root: str) -> MigrationPlan needs { std.sys.Fs } fails { std.sys.IoError }`
  - `pub fn render_plan(plan: MigrationPlan) -> str`

Rules (checked in this order): skip any path whose normalized lowercase form contains `trial1` with reason `trial1_cache`; skip `config.json`, `ea_token.txt`, `token.txt`, `dashboard_token.txt`, `.env*`, `*.log` with reason `secret`; skip `*.pkl` with reason `python_signal_cache`; plan `*.sqlite`/`*.sqlite3` as `Sqlite`; plan `*.json` as `JsonState`; plan `bt_*.csv` as `BarCsv`; skip everything else with reason `unsupported`. Planned target is `<blood_root>/state/imported/<legacy-relative-path>`. Dry-run never writes anything.

- [ ] **Step 1: Write failing migration-plan tests**

Create `packages/state/src/migrate_tests.blood`:

```blood
namespace ta_state

test "migration plan imports safe state and bars" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-migrate")?
        defer std.test.TempDir.close_quiet(move tmp)
        let legacy = tmp.join("legacy")?
        let blood = tmp.join("blood")?
        std.sys.Fs.make_dir_all(tmp.join("legacy/state")?)?
        std.sys.write_text(tmp.join("legacy/state/agents.sqlite")?, "placeholder")?
        std.sys.write_text(tmp.join("legacy/state/live.json")?, "{}")?
        std.sys.write_text(tmp.join("legacy/state/bt_XAUUSD.csv")?, "time,open,high,low,close,volume\n")?
        let plan = ta_state.plan_migration(legacy, blood)?
        let out = ta_state.render_plan(plan)
        assert out.contains("plan state/agents.sqlite")
        assert out.contains("plan state/live.json")
        assert out.contains("plan state/bt_XAUUSD.csv")
        assert !std.sys.Fs.exists(blood)?
    }
}

test "migration plan skips trial1 secrets pickles and config" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-migrate-skip")?
        defer std.test.TempDir.close_quiet(move tmp)
        let legacy = tmp.join("legacy")?
        let blood = tmp.join("blood")?
        std.sys.Fs.make_dir_all(tmp.join("legacy/state")?)?
        std.sys.write_text(tmp.join("legacy/state/bt_XAUUSD_trial1.csv")?, "x")?
        std.sys.write_text(tmp.join("legacy/state/signals_XAUUSD_M15_trial1.pkl")?, "x")?
        std.sys.write_text(tmp.join("legacy/state/dashboard_token.txt")?, "x")?
        std.sys.write_text(tmp.join("legacy/state/agents.log")?, "x")?
        std.sys.write_text(tmp.join("legacy/state/signals_XAUUSD_M15.pkl")?, "x")?
        std.sys.write_text(tmp.join("legacy/config.json")?, "{}")?
        let plan = ta_state.plan_migration(legacy, blood)?
        let out = ta_state.render_plan(plan)
        assert out.contains("skip state/bt_XAUUSD_trial1.csv trial1_cache")
        assert out.contains("skip state/signals_XAUUSD_M15_trial1.pkl trial1_cache")
        assert out.contains("skip state/dashboard_token.txt secret")
        assert out.contains("skip state/agents.log secret")
        assert out.contains("skip state/signals_XAUUSD_M15.pkl python_signal_cache")
        assert out.contains("skip config.json secret")
        assert !out.contains("plan ")
    }
}

test "missing legacy root fails closed" {
    provide { std.sys.Host } {
        let tmp = std.r#test.TempDir.with_prefix("ta-migrate-missing")?
        defer std.test.TempDir.close_quiet(move tmp)
        let r = try { ta_state.plan_migration(tmp.join("missing")?, tmp.join("blood")?)? }
        assert r.is_err()
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "migration plan"`.
Expected: FAIL with missing `plan_migration`.

- [ ] **Step 3: Implement the planner**

Walk `legacy_root/state` recursively using `std.sys.Fs.list` and directory entries (`DirEntry.kind == .Dir` / `.File`), plus non-recursive top-level files of `legacy_root` so root `config.json`/secret files are reported as skipped; skip traversal into `.git`, `node_modules`, `vendors`, and `__pycache__`. Check `std.sys.Fs.exists(legacy_root)?` first (it fails `IoError`; use `?`); a missing `legacy_root` fails with `std.sys.IoError { kind: std.sys.IoKind.NotFound, path: legacy_root.clone() }`; if `legacy_root/state` is missing just skip that subtree; if no candidate files exist return an empty plan. Normalize path separators to `/` when building relative paths. Apply the ordered skip/plan rules using the lowercased relative path for the `trial1` substring check and the lowercased basename for exact names/extensions: skip `trial1` anywhere with reason `trial1_cache`; skip `config.json`, `ea_token.txt`, `token.txt`, `dashboard_token.txt`, `.env*`, `*.log` with reason `secret`; skip `*.pkl` with reason `python_signal_cache`; plan `*.sqlite`/`*.sqlite3` as `Sqlite`; plan `*.json` as `JsonState`; plan `bt_*.csv` as `BarCsv`; skip everything else with reason `unsupported`. Build `MigrationPlan` sorted by relative path (`Vec<str>.sort()` is available; or sort decision entries by source). `render_plan` prints one line per entry: `plan <rel> <kind>` (lowercase kind labels `sqlite`, `json_state`, `bar_csv`) or `skip <rel> <reason>`, plus a summary line in the exact form `summary planned=<n> skipped=<m>` (so skipped-only output does not contain `plan `). It must not read file contents.

- [ ] **Step 4: Run tests to verify pass**

Run: `blood test -k "migration plan"`, `blood check`, `blood lint`.
Expected: all pass.

- [ ] **Step 5: Commit**

```powershell
git add packages/state
git commit -m "feat(state): add legacy migration dry-run planner"
```

---

### Task 8: CLI skeleton and end-to-end smoke

**Files:**
- Create: `apps/cli/package.blood`
- Create: `apps/cli/src/main.blood`
- Create: `apps/cli/src/main_tests.blood`

**Interfaces:**
- Consumes: `ta_domain`, `ta_state`, `ta_ops`.
- Produces:
  - `@derive(Eq, Show) pub enum CliCommand { Version, Help, ConfigCheck { path: str }, StateInit { root: str }, StateCheck { root: str }, AuditSecrets { root: str }, MigrateDryRun { from: str, to: str } }`
  - `@derive(Eq, Show) pub enum CliError { Unknown { command: str }, MissingArgument { flag: str }, Usage { detail: str } }`
  - `pub fn parse_cli(args: Vec<str>) -> CliCommand fails { CliError }`
  - `pub fn usage() -> str`
  - `pub fn main() -> u8` (uses `provide { std.sys.Host }`; returns 0 success, 1 command failure, 2 usage error)

Commands:
- `version` → `tradingagents blood 0.1.0`
- `help` / `--help` / no args → usage
- `config check <path>` → validate config; print `ok: config` or all errors to stderr; never echo secret values
- `state init --root <dir>` → create/open/close journal + control stores; print initialized paths; fail if existing DB is corrupt
- `state check --root <dir>` → open/read schema versions; print `ok: journal schema=2 control schema=1` or explicit error
- `audit-secrets [--root <dir>]` → run secret audit from root or cwd; print report; exit 1 on any hit/sensitive tracked/log hit
- `migrate --from <legacy> --to <blood> --dry-run` → print migration plan; missing `--dry-run` returns usage error

- [ ] **Step 1: Write failing CLI parser tests**

Create `apps/cli/src/main_tests.blood`:

```blood
namespace tradingagents_cli

test "parse version and help" {
    assert tradingagents_cli.parse_cli(["version"])? == .Version
    assert tradingagents_cli.parse_cli(["help"])? == .Help
    assert tradingagents_cli.parse_cli([])? == .Help
}

test "parse config state audit migrate commands" {
    let cfg = tradingagents_cli.parse_cli(["config", "check", "config.example.json"])?
    assert cfg == .ConfigCheck { path: "config.example.json" }
    let init = tradingagents_cli.parse_cli(["state", "init", "--root", "tmp"])?
    assert init == .StateInit { root: "tmp" }
    let audit = tradingagents_cli.parse_cli(["audit-secrets", "--root", "."])?
    assert audit == .AuditSecrets { root: "." }
    let mig = tradingagents_cli.parse_cli(["migrate", "--from", "a", "--to", "b", "--dry-run"])?
    assert mig == .MigrateDryRun { from: "a", to: "b" }
}

test "unknown or incomplete commands are usage errors" {
    try {
        let _ = tradingagents_cli.parse_cli(["nope"])?
        assert false
    } catch {
        e => { assert e is CliError.Unknown }
    }
    try {
        let _ = tradingagents_cli.parse_cli(["config", "check"])?
        assert false
    } catch {
        e => { assert e is CliError.Usage }
    }
    try {
        let _ = tradingagents_cli.parse_cli(["migrate", "--from", "a", "--to", "b"])?
        assert false
    } catch {
        e => { assert e is CliError.Usage }
    }
}
```

- [ ] **Step 2: Run tests to verify failure**

Run: `blood test -k "parse version"` and `blood test -k "usage errors"`.
Expected: FAIL because CLI package is missing.

- [ ] **Step 3: Implement the CLI**

Create `apps/cli/package.blood` with `name: "tradingagents_cli"`, `entry: "tradingagents_cli.main"`, `caps: [.Clock, .Env, .Fs, .Process, .Random, .Stdio]`, and deps:

```blood
deps: [
    Dep { name: "ta_domain", source: .Path { path: "../../packages/domain" } }
    Dep { name: "ta_state", source: .Path { path: "../../packages/state" }, caps: [.Clock, .Fs, .Random, .Stdio] }
    Dep { name: "ta_ops", source: .Path { path: "../../packages/ops" }, caps: [.Env, .Fs, .Process] }
]
```

Implement `parse_cli` by matching `std.os.args()` slices (remember `args[0]` is the first argument after the program; `std.os.args()` needs `std.sys.Env`). `parse_cli` is strict: no args, `help`, or `--help` -> `Help`; `version` -> `Version`; unknown first token -> `CliError.Unknown`; known command with missing/extra/misordered arguments, missing `--dry-run`, or missing flag value -> `CliError.Usage`/`CliError.MissingArgument`. Implement `main() -> u8` with `provide { std.sys.Host }`; it must not itself have a `fails` row, so catch I/O and command failures explicitly and print concise messages to stderr (`std.sys.Stdio.eprintln` does not fail; wrap `std.sys.Stdio.write_out(...)` in `catch` returning 1). Return exit codes 0/1/2. `state init` must create `<root>/state` with `std.sys.Fs.make_dir_all`, open journal then control stores (which migrate), close both with `defer`/close helpers, and never overwrite or ignore corrupt databases. `state check` opens both stores, reports `ok: journal schema=<j> control schema=<c>`, and closes both. `config check` reads the file (catch read failures), uses `parse_config` (`ConfigErrors` is its only failure type, so `match try { parse_config(text)? }` works), prints `ok: config` or every error message to stderr only, never raw secret values. `audit-secrets` defaults `--root` to `.` when omitted, calls `audit_repo` and `render_report`, exits 1 on any history hit, sensitive tracked path, or log hit, and 0 otherwise. `migrate --from <legacy> --to <blood> --dry-run` calls `plan_migration`, prints `render_plan`, and exits 0; `plan_migration` failures print an error and exit 1.

- [ ] **Step 4: Run tests and build smoke**

Run:

```powershell
blood test -k "parse"
blood check
blood lint
blood build tradingagents_cli.main -o tradingagents.exe
.\tradingagents.exe version
.\tradingagents.exe config check config.example.json
.\tradingagents.exe state init --root C:\Users\Samarth\AppData\Local\Temp\opencode\ta-smoke
.\tradingagents.exe state check --root C:\Users\Samarth\AppData\Local\Temp\opencode\ta-smoke
.\tradingagents.exe audit-secrets --root .
```

Expected: `tradingagents blood 0.1.0`; `ok: config`; `initialized: ...agents.sqlite ...dashboard.sqlite`; `ok: journal schema=2 control schema=1`; secret audit reports 0 history hits, 0 tracked sensitive files, 0 log hits and exits 0. Run `migrate --dry-run` against a temp legacy fixture and confirm it prints `skip ... trial1_cache` and does not create the target.

- [ ] **Step 5: Commit**

```powershell
git add apps/cli package.lock
git commit -m "feat(cli): add tradingagents command skeleton"
```

---

### Task 9: Documentation, slice parity matrix, and final verification

**Files:**
- Modify: `README.md`
- Modify: `AGENTS.md` (only if commands changed)
- Create: `docs/parity-matrix.md`

**Interfaces:**
- Consumes: all Slice 0 outputs.
- Produces: documented commands/safety boundaries and initial parity matrix rows for slice 0.

- [ ] **Step 1: Write slice 0 documentation**

Update `README.md` with: repo purpose, Blood `0.0.28` pin, build/test commands, CLI commands, config/state paths, dry-run/live-disabled/funded-zero/trial1-sealed status, and the no-Python/Node rule. Create `docs/parity-matrix.md` with a table mapping these legacy files to Blood disposition:
- `tests/test_config_schema.py` → ported (Task 2)
- `tests/test_risk_profile.py` → ported (Task 2)
- `tests/test_secret_audit.py` → ported (Task 6)
- `tests/test_state_store.py` → ported with fail-closed/corruption additions (Tasks 4–5)
- `tests/test_manifest.py` → baseline metadata portion ported (Task 3); full research manifest in Slice 5
Note that remaining legacy test files are added by their owning slices.

- [ ] **Step 2: Run the full Slice 0 verification gate**

```powershell
blood pkg lock
blood check
blood lint
blood test
blood build tradingagents_cli.main -o tradingagents.exe
git diff --check
git status --short
```

Expected: `ok: check`, 0 lint findings, all tests pass, build succeeds, `git diff --check` clean, only intended files tracked (no `state/`, `config.json`, `.exe`, `package.lock` generated and committed if changed).

- [ ] **Step 3: Verify legacy safety invariants**

From the legacy worktree run:

```powershell
git status --short
git diff --stat 5327d80 -- agents core execution market research strategies main.py runner.py config.json state
```

Expected: no changes to frozen paths/config/state (only the design/plan docs in the legacy repo). Do not inspect `trial1` data. In the new repo confirm `research/legacy/trial1_registration.json` contains only metadata and no forbidden keys.

- [ ] **Step 4: Commit and push the new repository**

```powershell
git add README.md docs/parity-matrix.md
git commit -m "docs: document Blood slice 0 foundation"
git push origin main
git rev-parse HEAD
git ls-remote origin refs/heads/main
```

Expected: local HEAD equals remote `main`; working tree clean. Report repository URL, branch, commit hash, and verified push result.

---

## Blood 0.0.28 API notes for implementers

Verified in scratch workspaces while reviewing this plan:
- Workspace manifests use `members: ["packages/*", "apps/*"]` and `toolchain: "0.0.28"`; `blood pkg lock`, `blood check`, `blood test`, and `blood build tradingagents_cli.main -o tradingagents.exe` all work from the workspace root. Tests run from the workspace root, so root-relative fixture paths such as `config.example.json` work.
- `std.Malformed` is a struct with `at: u64`: construct with `std.Malformed { at: 0 }`, compare with `==`, never `is`.
- `let mut` was removed; write `let` for locals. `Vec.push` takes its argument by `move`; use `.clone()` for `str` values that remain needed. Blood has no `as` cast (use `.to_u64()`, `.to_f64()`), no `+` string concatenation (use `std.text.join` or interpolation), and `str` slices such as `s[0..12]` are already `str`.
- `try { ...? }` wraps exactly one failure type. If the call inside can fail with multiple types (for example `std.sys.Fs.read_text` fails `IoError` and `Malformed`), use `try { ... } catch { e => ... }` or a `match` around a single-typed wrapper. `try`/`catch` also works as a value expression with a `fail` in the catch arm.
- Linear values (`TempDir`, `bsqlite.Database`, `JournalStore`, `ControlStore`) must be consumed on every exit path. In tests, immediately write `defer std.test.TempDir.close_quiet(move tmp)` after creating a `TempDir` and `defer ta_state.close_journal(move store)` after opening a store; this is required because `?` can return early. `TempDir.join` takes `t` by borrow, so using `tmp` after `defer close_quiet(move tmp)` is valid. Close wrappers destructure the linear struct (`let Store { db, path: _ } = store`) and call `bsqlite.Database.close(move db)`.
- `std.sys.Fs.exists(path)` fails `std.sys.IoError` (use `?` in tests); `std.sys.Fs.list(dir)` returns `DirEntry { name, kind: FileKind, hidden }` with `FileKind` variants `.File`, `.Dir`, `.Symlink`, `.Other`; `std.sys.Fs.stat(path).len` is the byte size; `std.sys.Fs.make_dir_all` and `write_atomic` work with `/` separators on Windows; `std.path.parent_view("state.json")` returns `.Some("")` so check `p.len() > 0` before `make_dir_all`.
- `bsqlite.Database.open_rw(path)` opens/creates a writable database (creating missing parents), while `Database.open(path)` is read-only. `Database.exec` accepts multi-statement SQL and `PRAGMA journal_mode=WAL`; `Database.query` returns `RowSet` with `.len()` and `.cell(row, col) -> Option<view OwnedVal>` (use `.as_i64()`, `.as_str()` and `.clone()`); `bsqlite.error_text(e)` formats `bsqlite.Error`. `Database.set_busy_timeout(mut db, std.time.millis(5000))` is a method call; `Database.close(move db)` is deferred with `defer bsqlite.Database.close(move db)`.
- `std.json.Cursor.new(std.bytes.of_str(text))` borrows its byte buffer: validate inside the function and never return a `Cursor`. `next_doc` advances the parent and returns `Option<Cursor>`; use `kind()`, `next_doc()`, then a second `next_doc()` to require exactly one document.
- `regex.Matcher.compile(pat, regex.CompileOptions {})` fails `regex.Refused`; `regex.is_match(matcher, text)` tests a match. Blood string literals need `\\b` to give regex `\b`. The `regex` package is pure and needs no caps; `blood pkg add`/manifest deps update `package.lock`.
- `std.sys.Process.run(cmd)` fails `std.sys.IoError` or `std.sys.Nonzero { output }`; `std.sys.Output` has `status: std.sys.Exit`, `stdout`, `stderr`, `timed_out`, `elapsed_ms`. Construct a fail-closed I/O error as `std.sys.IoError { kind: std.sys.IoKind.Other { code: 1 }, path: ... }`.
- `std.sys.Clock.wall().ns.to_f64()` gives epoch nanoseconds; divide by `1_000_000_000.0` for seconds. `std.sys.Stdio.eprintln` does not fail; `write_out` fails `std.sys.IoError`.
- `@derive(Eq, Show)` works on structs/enums with `Vec<str>` fields; `is` tests enum variants (including struct variants) but not structs; `@derive(std.Json)` decodes nested structs, `Vec<str>`, bool, f64, and u64.

## Self-Review

**Spec coverage (Slice 0 rows):**
- New Blood workspace/repo + pinned toolchain: Task 0.
- `legacy_baseline.json` manifest and metadata-only `trial1` snapshot: Task 3.
- Domain config/types/clock/risk profile: Tasks 1–2.
- State SQLite/JSON/migrations/corrupt-state/import skeleton: Tasks 4, 5, 7.
- CLI skeleton: Task 8.
- Secret audit: Task 6.
- Docs/parity matrix/verification/push: Task 9.
- Remaining spec slices (market, strategies, risk/execution, broker, research, API, UI, forecast/ops, integration) are intentionally separate plans per the writing-plans scope check.

**Review Focus coverage:**
1. Wrong config shapes/secrets: Task 2 tests (`top-level non-object`, `errors are aggregated`, `redacted summary`) and Task 1 (`non-UTC offsets are rejected`).
2. Corrupt/legacy SQLite/JSON: Tasks 4 (`legacy database missing login columns migrates`, `corrupt database fails closed`) and 5 (`missing JSON state is explicit`, `malformed JSON state is explicit`, `non-object JSON state is wrong shape`, trailing document check).
3. Trial1/secret/pickle paths: Tasks 6 (`sensitive tracked paths are detected` including `.env`/`.pkl`, `rendered report never echoes matched secret`) and 7 (`migration plan skips trial1 secrets pickles and config`, `missing legacy root fails closed`).
4. Atomic write failure: Task 5 (`write through unusable parent fails without partial state` asserts no child file and unchanged blocker).
5. Invalid CLI args/unpinned toolchain: Tasks 0 and 8 (`unknown or incomplete commands are usage errors`, workspace check/test with `toolchain: "0.0.28"` and committed `package.lock`).

**Type consistency check:** package names/namespaces are consistently `ta_domain`, `ta_state`, `ta_ops`, `tradingagents_cli`; state paths are `<root>/state/agents.sqlite` and `<root>/state/dashboard.sqlite`; migration targets are `<blood>/state/imported/<relative>`; error names and function signatures in later tasks match earlier `Interfaces` blocks. Task 5 exposes `is_single_json_object` instead of returning a borrowed `Cursor`. All tests using linear resources (`TempDir`, stores, databases) consume them with `defer` close helpers on every path; all `std.Malformed` assertions use struct equality with `{ at: 0 }`.
