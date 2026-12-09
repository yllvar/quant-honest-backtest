# Metrics that matter (13)

Judge a strategy by more than CAGR. Every number below should appear next to
any claimed edge — this skill’s `report()` prints most of them automatically.

| Metric | Meaning | Why it matters |
|---|---|---|
| CAGR | Annualised compound growth | Comparable across strategies/periods |
| Volatility | Std of returns, annualised | The risk you actually ate; drives sizing |
| Sharpe | Excess return per unit vol | Efficiency, but sample-length sensitive (see t-stat) |
| Sortino | Return per unit *downside* vol | Penalises only harmful wiggle |
| **t-stat** | Sharpe × √years | **Is it distinguishable from luck? >2 bare minimum, ≥3 after many variants** |
| Max drawdown | Worst peak-to-trough loss | The number that decides if you can hold it |
| Time under water | Longest below prior peak | Patience/attrition cost |
| Calmar | CAGR / max drawdown | Return per unit of pain |
| Turnover | Annual traded notional multiple | Cost exposure: high turnover needs high gross edge |
| Hit rate / payoff | Win % and avg win/loss sizes | Hit rate alone is meaningless without payoff |
| Alpha / beta | Return vs market regression | Beta ≈ market + alpha ≈ 0 ⇒ no edge, just exposure |
| VaR / Expected shortfall | Loss at 95/99% tail; mean loss beyond | ES is better for fat tails |
| Skewness | Asymmetry of returns | Negative skew = small gains, rare big losses (short vol, carry) |

## How to read a results table

1. Is **net** much worse than **gross**? → cost-sensitive; real edge must survive 2× costs.
2. Does the **hold-out** look like the full sample? → if much worse, likely overfit.
3. Is the **t-stat** above 2 (ideally 3)? → otherwise, could be luck.
4. Is the **drawdown** something you would survive emotionally *and* financially?
5. Does it beat the **benchmark** on Sharpe, not just CAGR?

## Worked reading (synthetic run — random data, so ≈0 is correct)

```
XS momentum 12-1 | avg annual turnover: 12.7x | hold-out starts 2020-01-01
                              years  CAGR %  Vol %  Sharpe  t-stat  MaxDD %  Hit rate %
XS momentum 12-1 (net, full)       20.7   -1.30  15.73    0.00   -0.02   -53.25        51.0
XS momentum 12-1 (gross, full)     20.7   -0.03  15.72    0.08    0.35   -45.97        51.1
```

Reading: gross ≈ 0 (correct on noise), net < 0 purely from costs at 12.7×
turnover, t-stat ≈ 0. Any *positive* net Sharpe here would prove leakage.
Lessons you can reuse: [Sharpe](https://hft.md/formulas/risk/sharpe-ratio/) ·
[t-stat](https://hft.md/formulas/statistics/t-statistic/) ·
[max drawdown](https://hft.md/formulas/risk/max-drawdown/) ·
[expected shortfall](https://hft.md/formulas/risk/expected-shortfall/)
