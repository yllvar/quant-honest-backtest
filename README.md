# honest-backtest

Audit and build backtests that don't lie: the 12 pitfalls, a 25-point pre-flight checklist, next-bar execution, costs on every trade, and net/gross full-sample plus untouched hold-out verdicts.

![license](https://img.shields.io/badge/license-MIT%20code%20·%20CC%20BY%204.0-blue) ![skill](https://img.shields.io/badge/Claude%20Code-skill-191919) ![version](https://img.shields.io/badge/version-0.2.0-D97757)

Builds on the honest-backtesting method from an open-source quant course:
signals from past data only, costs charged on every trade, and the discipline
that a result which looks brilliant on random data is a bug, not an edge.

## What this skill does

When you describe a trading idea (or point it at a backtest you wrote), Claude
using this skill will:

1. Pin the idea into a spec with a written rejection rule.
2. Check data honesty (point-in-time universes, publication lags, adjusted prices).
3. Implement with **next-bar execution** and costs on every trade.
4. Run the **random-data sanity test first** (`--synthetic`) — leakage detector.
5. Walk the 25-point checklist and end with a ranked verdict: believable /
   promising-but-fragile / bug, with the next 3 robustness tests.

It is an **authoring + self-audit** skill. For a hostile review of someone
else's finished file use [`quant-backtest-skeptic`](https://github.com/yllvar/quant-backtest-skeptic);
for pure significance questions use [`quant-is-edge-real`](https://github.com/yllvar/quant-is-edge-real).

## When to use it — and when not

**Use it when:** "write a backtest for this idea", "check my backtest for
look-ahead", "is this Sharpe believable?", "audit this against the checklist".

**Use a different skill when:** the file was written by someone else and needs
a hostile review (`backtest-skeptic`); you're tuning parameters walk-forward
(`walk-forward-validation`); you only need a t-stat number (`is-edge-real`).

## Install

Personal (available in every project):

```bash
git clone https://github.com/yllvar/quant-honest-backtest.git ~/.claude/skills/honest-backtest
```

Per-project:

```bash
mkdir -p .claude/skills
git clone https://github.com/yllvar/quant-honest-backtest.git .claude/skills/honest-backtest
```

Or download the release zip from
[Releases](https://github.com/yllvar/quant-honest-backtest/releases), unzip,
and place the `honest-backtest/` folder in either skills directory.

### Requirements

- A Claude skill-capable client (Claude Code, or claude.ai with skills enabled).
- No runtime dependencies of its own — this is an instructions + references
  skill. (Strategies you backtest with it may want Python + the
  [`quant-backtest-engine`](https://github.com/yllvar/quant-backtest-engine) skill.)

## Try it

Ask Claude:

- "Write a backtest for this momentum idea, with costs and a hold-out"
- "Check my backtest.py for look-ahead bias before I trust it"
- "Is this result believable? It has a Sharpe of 2.1 in-sample"

Or invoke directly in Claude Code: `/honest-backtest`

## Worked example

An audit excerpt in the output format this skill produces:

> **FAIL look-ahead** — signal uses same-day close and trades at that close (line 42). Fix: `backtest(..., lag=1)` so weights at *t* earn from *t+1*. After fix, `--synthetic` Sharpe drops 1.9 → 0.1: the "edge" was the leak.
> **FAIL hold-out touched** — parameters re-tuned after seeing hold-out stats 3 times. Fix: freeze parameters, re-run the untouched last 30% exactly once.
> **Verdict: FIX** (2 fails). Next tests: 2× costs; crisis sub-period; parameter plateau 180/210/252.

And the sanity check it will always run first — a real `--synthetic` report
(random data; near-zero gross is *correct*, net < 0 is just costs):

```
XS momentum 12-1 (net, full)       20.7   -1.30  15.73    0.00   -0.02   -53.25        51.0
XS momentum 12-1 (gross, full)     20.7   -0.03  15.72    0.08    0.35   -45.97        51.1
```

## How it works

Claude matches your request against the `SKILL.md` description, loads the
workflow, then reads only the reference it needs: `pitfalls.md` (the 12 ways
backtests lie, each with a detector and fix), `checklist.md` (25-item
pre-flight audit), `metrics.md` (13 metrics and how to read a results table),
plus a shared `glossary.md`. Progressive disclosure keeps each turn cheap.

## Failure modes (read before trusting it)

- **Leakage that survives a glance** — full-sample normalisation, same-bar
  fills, fundamentals before publication. Detector: the `--synthetic` run.
- **Variant amnesia** — "tried a few things" where "a few" was 200. The
  t-stat hurdle must scale with the variant count (≥3 after many tries).
- **Benchmark-free boasting** — CAGR quoted, beta and drawdown hidden.
- **Hold-out peeking** — touching the hold-out converts it into training data.

## Troubleshooting

- **Amazing results** — assume leakage (above) before celebrating anything.
- **Net ≈ gross at high turnover** — costs probably aren't wired; verify
  turnover × bps ≈ observed drag.
- **Hold-out window surprises** — engine reports use the last 30% by default;
  read the printed hold-out start date before comparing runs.

## Repository layout

```
honest-backtest/
├── SKILL.md            # trigger description + workflow (loaded when the skill fires)
├── references/
│   ├── pitfalls.md     # 12 pitfalls: spot-it + fix
│   ├── checklist.md    # 25-item pre-flight audit
│   ├── metrics.md      # 13 metrics + how to read a results table
│   └── glossary.md     # shared plain-English terms (vendored, pinned)
├── evals/
│   └── trigger-cases.yml   # should / should-not trigger tests
└── .factory.lock.json  # pinned shared-component hashes
```

## References in this repo

- `references/pitfalls.md` · `references/checklist.md` · `references/metrics.md` · `references/glossary.md`

## Scripts

None bundled — instructions and references only. Pair with
[`quant-backtest-engine`](https://github.com/yllvar/quant-backtest-engine) for
the runnable engine the audits assume.

## Related skills

- [`quant-backtest-skeptic`](https://github.com/yllvar/quant-backtest-skeptic) — hostile review of a finished file
- [`quant-is-edge-real`](https://github.com/yllvar/quant-is-edge-real) — t-stat/significance only
- [`quant-walk-forward-validation`](https://github.com/yllvar/quant-walk-forward-validation) — parameter selection without peeking
- [`quant-backtest-engine`](https://github.com/yllvar/quant-backtest-engine) — the runnable engine

## Versioning & provenance

Version `0.2.0` (see `CHANGELOG.md`). Built by a skill factory from an
open-source course repository — see `NOTICE` for attribution. Shared
components are vendored copies pinned in `.factory.lock.json`; fixes land via
factory syncs (see `CONTRIBUTING.md`).

## Licence

Dual licence: **code MIT** (`LICENSE`), **prose CC BY 4.0**
(`LICENSE-CC-BY.md`), attribution in `NOTICE`. Educational only, not
financial advice.
