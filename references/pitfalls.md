# The 12 pitfalls — detectors and fixes

Each pitfall: what it is, how to spot it in code/results, and the fix. A
backtest is only believable after all twelve have been checked explicitly.

| # | Pitfall | Spot it | Fix |
|---|---|---|---|
| 1 | **Look-ahead bias** — using information not yet available (today’s close to trade at today’s close, full-sample statistics, earnings before publication) | Suspiciously smooth curve; performance collapses when signals are lagged one bar | Weights decided at *t* earn returns from *t+1* (`backtest(..., lag=1)`); rolling/expanding statistics only; fundamentals lagged to publication date |
| 2 | **Survivorship bias** — testing only on assets that exist today | Universe is “current S&P 500” or “today’s top-100 coins”; dead assets missing | Point-in-time constituent lists incl. delisted assets; if impossible, state the optimistic bias in every result |
| 3 | **Ignoring costs** — assuming free trading at the closing price | No cost line in results; gross ≈ net | Charge commissions + half-spread + slippage on every trade (default 10 bps/unit turnover; crypto 20; add borrow/funding where relevant); re-check at 2× costs |
| 4 | **Unrealistic fills / capacity** — trading any size at the quoted price | Turnover huge vs daily volume; limit orders fill whenever touched | Cap trade size at a small % of daily volume; model market impact; limit fills only on trade-through. Liquidity lessons: [square-root impact](https://hft.md/formulas/market-making/square-root-impact/) |
| 5 | **Data snooping** — trying many variants, reporting the best | Oddly specific parameters (37-day lookback, RSI 23 in isolation) | Write the hypothesis first; count and log every variant; demand higher t-stat (≥3 after many tries); prefer round/default parameters param plateaus over spikes |
| 6 | **Overfitting** — flexible model learns the noise | In-sample superb, barely-tested out-of-sample; dozens of knobs | Fewer parameters; round defaults; sensitivity table around chosen values (neighbouring parameters should give similar results) |
| 7 | **No out-of-sample test** — tuned and judged on the same data | Only full-sample stats reported | Train → validation → untouched hold-out; look at the hold-out once (last 30% in this repo’s `report()`) |
| 8 | **Short / one-regime sample** — five bull years “prove” a strategy | Sample < one full cycle; no sideways/crash period | Require ≥1 crash and ≥1 sideways period; sub-period stats; remember t ≈ Sharpe × √years — short samples cannot prove edges |
| 9 | **Bad data** — splits, missing days, timezone/entry errors | Jumps > 20–30% that reverse next day; gaps at known split dates | Plot raw data; adjusted prices; align timestamps; validate downloader output before any signal work |
| 10 | **Ignoring risk** — judging by total return only | No drawdown/vol figures next to the CAGR | Report max drawdown, time under water, worst month; size by risk first ([position sizing](../README.md) is a sibling skill: `quant-position-sizing-risk-policy`) |
| 11 | **Hidden beta / leverage** — “market-neutral” strategy that is secretly long the market | Returns correlate ~1 with benchmark; beta ≠ 0 | Regress strategy returns on the market/factors; report alpha **and** beta; de-lever before claiming alpha |
| 12 | **Past ≠ future** — edges decay, crowd, or regime-shift after publication | Edge known since decades; live/paper results decay steadily | Expect shrinkage vs paper/backtest; pre-written kill-switch rules; paper-trade before live (see `quant-paper-trading-runbook`) |

## The random-data sanity test (do this first)

Run the strategy on synthetic/random data (`--synthetic`). Random data has no
edge by construction, so a strategy that “works” there has leakage
(almost always pitfall #1) or a bug. This is the cheapest audit there is.

## Detector prompts (one per pitfall)

For any suspected pitfall, ask for a 3-line pandas detector before fixing:
e.g. look-ahead → lag all signals by one bar and re-run; survivorship →
diff today’s universe against a point-in-time list; costs → re-run at
0/10/20/40 bps and plot net Sharpe vs cost.
