# Blood Rebuild Slice 2: Strategies and replay — Implementation Plan

**Goal:** Port legacy five voters/consensus, five research engines, arbiter, registry/promotion, pipeline, causal replay engine, and separate live-lean vs historical-replay policies. F1-F4 corrected semantics.

**Architecture:** New `packages/strategies` depending on `ta_domain`, `ta_market`. Pure logic; replay uses next-bar fills, gaps, costs, SL-first, partial/BE/trail/time-stop in replay policy only; lean live policy excludes removed gates.

**Tech Stack:** Blood 0.0.28; `ta_domain`, `ta_market`, `ta_state`.

## Tasks (high level)
1. Bootstrap `packages/strategies`.
2. Port five voters (trend, mean-reversion, breakout, etc.) using shared indicators.
3. Consensus aggregation with vote weights.
4. Five independent research engines.
5. Arbiter combining research + quant votes.
6. Registry and promotion state (SQLite).
7. Strategy pipeline orchestration.
8. Causal replay engine: next-bar fills, gaps, costs, SL-first, partial close at 1R, BE, ATR trail, time stop, cooldown, dead-market filter (replay policy only).
9. Lean live policy: five voices only, no cooldown/dead-market/live management.
10. Tests + parity fixtures.

## Verification
`blood pkg lock`, `blood check`, `blood lint`, `blood test`, build. Commit/push per task.
