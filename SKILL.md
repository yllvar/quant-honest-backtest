---
name: honest-backtest
description: Audit and build daily-bar backtests against the 12 pitfalls and the pre-flight checklist, with next-bar execution, costs on every trade, and net/gross full-sample plus untouched hold-out reporting. Use when writing a backtest from an idea, checking a backtest you just wrote for look-ahead/survivorship/data-snooping, or deciding whether a result is believable.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Honest backtest

## When to use / when not

- Use when: implementing a strategy backtest, or auditing your own fresh backtest before believing it.
- Do not use for: a hostile review of someone else's finished file (use `backtest-skeptic`); a pure statistics question (use `is-edge-real`); choosing parameters on past data only as the main task (use `walk-forward-validation`).

## Workflow

1. **Write the spec first.** Idea + economic reason, who is on the other side, universe, signal, sizing, rebalance, costs, benchmark, and what result would make you reject it. No spec, no code.
2. **Check the data.** Adjusted prices; point-in-time universe or disclose survivorship bias; fundamentals from publication date; aligned timestamps. See `references/checklist.md` (Data group).
3. **Implement with next-bar execution.** Signals from past data only; weights decided at close *t* earn returns from *t+1*; charge costs on every trade (default 10 bps/unit turnover, crypto 20). Never same-bar fills.
4. **Run the random-data sanity test.** `--synthetic` first: a strategy that looks brilliant on noise has leakage. Find the bug before touching real data.
5. **Report honestly.** Net **and** gross; full sample **and** untouched last-30% hold-out; t-stat ≈ Sharpe × √years (>2 bare minimum, ≥3 if many variants were tried — count them); max drawdown and turnover alongside Sharpe.
6. **Walk the checklist.** Go through `references/checklist.md` group by group (Hypothesis, Data, Simulation, Evaluation, Before paper trading). Mark pass/fail/N-A with a one-line reason each; propose a concrete fix for every fail.
7. **Verdict + next tests.** End with: verdict (believable / promising-but-fragile / bug), the top issues ranked, and the next 3 robustness tests (cost doubling, sub-periods, neighbouring parameters).

## Pitfall detectors

For each of the 12 pitfalls in `references/pitfalls.md`, be able to name the concrete check (e.g. look-ahead: shift signals one bar and confirm performance collapses only if it was leaking; data snooping: count variants tried).

## Worked example

Audit excerpt (format to imitate — numbers from a real checklist run pattern):

> **FAIL look-ahead** — signal uses same-day close and trades at that close (line 42). Fix: `backtest(..., lag=1)` so weights at *t* earn from *t+1*. After fix, `--synthetic` Sharpe drops 1.9 → 0.1: the "edge" was the leak.
> **FAIL hold-out touched** — parameters were re-tuned after seeing hold-out stats 3 times. Fix: freeze parameters, re-run the untouched last 30% exactly once.
> **Verdict: FIX** (2 fails). Next tests: 2× costs; crisis sub-period; parameter plateau 180/210/252.

## Decision table

| Situation | Action |
|---|---|
| `--synthetic` net Sharpe > 0.5 | Stop: leakage or bug. Lag signals, check full-sample stats, re-run. |
| Net hold-out t-stat < 2 (or < 3 with many variants) | Unproven: more data needed or reject; state years-to-trust. |
| Gross works, net dies at 2× costs | Cost story, not an edge: reject or lower turnover by design. |
| Hold-out ≪ full sample | Overfit: return to spec; fewer/rounder parameters; walk-forward. |
| All checklist pass + t ≥ 3 + plateau params | Believable *hypothesis*: proceed to paper trading, not live. |

## Failure modes

- **Leakage that survives a glance**: full-sample normalisation, same-bar fills, fundamentals before publication. The `--synthetic` run is the detector.
- **Variant amnesia**: "tried a few things" where "a few" was 200 — the t-hurdle must scale with count.
- **Benchmark-free boasting**: CAGR quoted, beta/drawdown hidden. Always regression-check alpha.
- **Hold-out peeking**: touching the hold-out repeatedly converts it into training data.

## Troubleshooting

- **Results look amazing** — assume leakage (see Decision table row 1) before celebrating anything.
- **Net ≈ gross despite high turnover** — costs probably not wired (`a.cost_bps`); verify turnover × bps ≈ observed drag.
- **`No data downloaded`** — check tickers/internet, or run `--synthetic` offline.
- **Hold-out window surprises** — `report()` uses the last 30% by default; read the printed hold-out start date before comparing runs.

## References (read only what the task needs)

- `references/checklist.md` — 25-item pre-flight checklist, the audit workflow.
- `references/pitfalls.md` — the 12 ways backtests lie, each with spot-it/fix.
- `references/metrics.md` — the 13 metrics and how to read a results table.
- `references/glossary.md` — plain-English terms, when present.

## Output format

Spec summary → results table (net/gross × full/hold-out) → checklist verdict per item → ranked issues with fixes → next 3 tests. Never invent numbers: show real run output.
