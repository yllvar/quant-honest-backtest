# Pre-flight checklist (25 items)

Audit mode: run through every item, mark **pass / fail / N-A** with a one-line
reason, and propose a concrete fix for each fail. Bring this list to any
backtest review — it is the workflow this skill enforces.

## Hypothesis (3)

1. One-sentence hypothesis written **before** testing, with an economic reason (who is on the other side?).
2. Rejection rule decided in advance (what result kills the idea?).
3. Every variant tried is counted/logged (data-snooping control).

## Data (5)

4. Adjusted prices (splits/dividends handled).
5. Point-in-time universe, or survivorship bias explicitly disclosed.
6. Fundamentals/events used only from publication date.
7. Timestamps aligned across assets; no silent missing-day fills.
8. Raw data plotted/eyeballed for bad ticks and split artefacts.

## Simulation (6)

9. Signals use past data only; trades execute **next bar** (`lag=1`).
10. Costs charged on every trade (default 10 bps/unit turnover; crypto 20; borrow/funding when short/perp).
11. Position sizing defined in advance (not fitted to results).
12. Fill/capacity realism: size vs daily volume checked.
13. `--synthetic` run done first — result on random data ≈ 0 (no leakage).
14. Benchmark defined and computed the same way.

## Evaluation (8)

15. Net **and** gross reported.
16. Full sample **and** untouched hold-out reported.
17. t-stat reported (t ≈ Sharpe × √years; >2 minimum, ≥3 if many variants).
18. Max drawdown, time under water, turnover reported alongside Sharpe/CAGR.
19. Hidden beta checked (regression alpha/beta/R²).
20. Sub-period / regime breakdown (bull, crash, sideways) inspected.
21. Parameter sensitivity: neighbouring round parameters give similar results (plateau, not spike).
22. Cost sensitivity: edge survives 2× assumed costs.

## Before paper trading (3)

23. Kill-switch rules written (max daily loss, max drawdown, what proves it wrong).
24. Variant log + spec saved, so paper results can be compared honestly.
25. Paper-trading runbook exists (see sibling skill `quant-paper-trading-runbook`); no live money yet.

## Audit output format

```
Hypothesis:  pass — spec dated before first run (research/x-spec.md)
Data:        fail — universe is today's index (survivorship). Fix: PIT constituents or disclose bias in every number.
Simulation:  pass — next-bar via lag=1; costs 10bps; --synthetic Sharpe 0.05 (clean)
Evaluation:  fail — hold-out touched 3x during tuning. Fix: freeze params, re-run untouched last 30% once.
...
Verdict: FIX (2 fails) — fix data + hold-out discipline, then re-audit.
Next 3 tests: cost x2 sweep; crisis sub-period; param plateau 180/210/252.
```
