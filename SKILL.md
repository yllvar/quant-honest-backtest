---
name: honest-backtest
description: Audit and build daily-bar backtests against the 12 pitfalls and the pre-flight checklist, with next-bar execution, costs on every trade, and net/gross full-sample plus untouched hold-out reporting. Use when writing a backtest from an idea, checking a backtest you just wrote for look-ahead/survivorship/data-snooping, or deciding whether a result is believable.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE.md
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

## References (read only what the task needs)

- `references/checklist.md` — 25-item pre-flight checklist, the audit workflow.
- `references/pitfalls.md` — the 12 ways backtests lie, each with spot-it/fix.
- `references/metrics.md` — the 13 metrics and how to read a results table.
- `references/glossary.md` — plain-English terms, when present.

## Output format

Spec summary → results table (net/gross × full/hold-out) → checklist verdict per item → ranked issues with fixes → next 3 tests. Never invent numbers: show real run output.
