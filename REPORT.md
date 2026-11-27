# Are Share Returns Really Normal? Risk Metrics for Equity Returns

**Project:** Stock Return Analysis & Risk Metrics
**Stack:** Python, Pandas, NumPy, SciPy, Matplotlib

> **Data note.** The numbers and figures in this report come from the pipeline run on **simulated** data (GARCH(1,1) with Student-t innovations, seed 42, about 2,500 trading days, four stocks). This environment had no market-data access. The simulation shows that the code detects fat tails and volatility clustering when they exist. It is **not** evidence about real JSE or US shares. To produce real findings, run `python src/risk_analysis.py --tickers ...` and update Section 5.

## 1. Question

Many risk models assume daily returns are normally distributed. Is that assumption adequate for equities, and what does it cost when it fails? In particular, how does a normal-based Value at Risk (VaR) compare with one based on the actual historical distribution?

## 2. Data and Method

- **Prices:** adjusted daily closes (yfinance or CSV). Demo mode simulates four correlated stocks.
- **Returns:** log return r_t = ln(P_t / P_{t-1}); simple returns are also computed. Log returns are used for statistics because they add across time.
- **Volatility:** standard deviation of daily returns, annualised by the square root of 252. Rolling volatility uses a 60-day window.
- **Drawdown:** price divided by its running maximum, minus one.
- **VaR (1-day, as a fraction of position value):**
  - *Historical:* the empirical (1-c) quantile of returns.
  - *Parametric:* mean + z·σ under a normal assumption.
  - *Cornish-Fisher:* parametric VaR with the z-score adjusted for sample skewness and excess kurtosis.
  - *CVaR (expected shortfall):* average loss on days beyond the historical VaR.
- **VaR backtest:** for each day, VaR is estimated from the prior 500 returns and compared with the next day's return. The Kupiec proportion-of-failures test checks whether the exception rate equals 1 - c.
- **Normality:** skewness, excess kurtosis, Jarque-Bera, Shapiro-Wilk (last 5,000 observations), Kolmogorov-Smirnov on standardised returns, Q-Q plot, and a Student-t fit to estimate degrees of freedom.

## 3. Results (simulated demo data)

### 3.1 Summary statistics

| Stock | Ann. return | Ann. vol | Max drawdown | Skew | Excess kurtosis |
|---|---|---|---|---|---|
| A | 1.7% | 14.6% | -43.8% | 0.13 | 3.11 |
| B | 3.8% | 12.8% | -22.1% | 0.44 | 6.97 |
| C | 21.2% | 13.6% | -14.5% | 0.06 | 3.69 |
| D | 0.9% | 14.1% | -46.3% | 0.43 | 4.63 |

A normal distribution has excess kurtosis of 0. Every series is far fatter-tailed than that.

![Prices](figures/01_prices.png)
![Rolling volatility](figures/02_rolling_vol.png)

Rolling volatility moves in clusters rather than staying flat, which is the signature of volatility clustering. A single full-sample volatility figure hides this.

### 3.2 Normality tests

All four series reject normality under Jarque-Bera (p effectively 0), Shapiro-Wilk (p around 1e-23 to 1e-25) and Kolmogorov-Smirnov (p below 0.0001). Fitted Student-t degrees of freedom are about 4.2 to 5.4, close to the value of 5 used in the simulation, which is a useful check that the estimator recovers the truth.

![Distribution and Q-Q](figures/05_distribution_qq.png)

The Q-Q plot bends away from the line at both ends: extreme days are more frequent and larger than a normal distribution predicts.

### 3.3 Value at Risk

| Stock | Conf. | Historical | Parametric | Cornish-Fisher | Hist. CVaR |
|---|---|---|---|---|---|
| A | 95% | 1.46% | 1.50% | 1.41% | 2.07% |
| A | 99% | 2.42% | 2.13% | 2.70% | 3.05% |
| B | 95% | 1.27% | 1.31% | 1.09% | 1.75% |
| B | 99% | 1.95% | 1.86% | 2.86% | 2.56% |
| C | 95% | 1.22% | 1.32% | 1.24% | 1.82% |
| C | 99% | 2.27% | 1.91% | 2.60% | 2.87% |
| D | 95% | 1.34% | 1.45% | 1.26% | 1.92% |
| D | 99% | 2.23% | 2.06% | 2.67% | 2.87% |

At 95% the methods agree closely. At 99% parametric VaR is lower than historical VaR for every stock (for example 1.91% vs 2.27% for C): the normal model understates tail risk where it matters most. Cornish-Fisher can overshoot (Stock B: 2.86% vs 1.95%) because it is sensitive to the estimated kurtosis.

### 3.4 Backtest at 99% (500-day rolling window)

| Stock | Expected exceptions | Historical | Kupiec p | Parametric | Kupiec p |
|---|---|---|---|---|---|
| A | 20 | 23 | 0.51 | 31 | 0.022 |
| B | 20 | 28 | 0.090 | 32 | 0.013 |
| C | 20 | 20 | 1.00 | 29 | 0.058 |
| D | 20 | 25 | 0.28 | 29 | 0.058 |

Historical VaR passes the Kupiec test at the 5% level for all four stocks (B is borderline). Parametric VaR is breached about 45% to 60% more often than intended and is rejected for A and B. The Kupiec test checks only the exception count, not whether exceptions cluster; a fuller backtest would add Christoffersen's independence test.

### 3.5 Correlation and drawdowns

Pairwise correlations are about 0.32 to 0.35 by construction (a shared market factor). In real markets correlations tend to rise in sell-offs, so a static matrix can understate diversification risk in a crisis.

![Correlation](figures/03_correlation.png)
![Drawdowns](figures/04_drawdowns.png)

## 4. Discussion

1. **Normality is a poor description of daily returns when tails are fat.** With excess kurtosis of 3 to 7, extreme moves are far more common than a normal model implies.
2. **The error is concentrated in the tail.** Normal and historical VaR are similar at 95% but diverge at 99%.
3. **Volatility is not constant.** A single volatility estimate is too low in turbulent periods and too high in calm ones. Models such as GARCH or EWMA address this.
4. **Historical VaR is simple and tends to backtest better**, but it relies on the past window containing a representative tail and reacts slowly to regime changes.

## 5. Findings

These findings are from the **simulated demo run** (see data note at the top). They show what the pipeline reports; they are not claims about real markets.

| Item | Result (simulated data) |
|---|---|
| Tickers and date range | STOCK_A to STOCK_D, 2,499 daily returns (about 10 years of trading days) |
| Excess kurtosis range | 3.11 to 6.97 (normal = 0) |
| Skewness range | 0.06 to 0.44 |
| Normality rejected? | Yes, for all four series under Jarque-Bera, Shapiro-Wilk and Kolmogorov-Smirnov |
| Fitted Student-t degrees of freedom | 4.2 to 5.4 |
| 99% VaR: historical vs parametric | Parametric lower than historical for all four stocks (e.g. Stock C: 1.91% vs 2.27%) |
| Backtest exceptions vs expected (20) | Historical: 20 to 28. Parametric: 29 to 32 |
| Kupiec test at 5% | Historical passes for all four. Parametric rejected for A (p=0.022) and B (p=0.013), borderline for C and D (p=0.058) |
| Max drawdown range | -14.5% to -46.3% |
| Average pairwise correlation | About 0.34 |

**Key finding:** when returns have fat tails and volatility clustering, normality is rejected and a normal-based 99% VaR understates tail risk. It was breached roughly 45% to 60% more often than intended, while historical VaR stayed close to its target rate.

**To confirm on real data:** rerun with your own tickers and check whether the same pattern holds. Useful comparisons are JSE vs US shares and calm vs crisis periods.

## 6. Limitations

- Demo results are simulated and reflect the assumptions built into the generator.
- One-day, single-asset VaR; no portfolio aggregation, liquidity or stress testing.
- Adjusted prices and non-trading days can affect real-data results (JSE and NYSE holiday calendars differ).
- Mean returns are included in parametric VaR; some practitioners assume zero mean for short horizons.
- Tests on large samples reject normality for tiny deviations, so effect size (kurtosis, tail error) matters more than p-values.

## 7. Next steps

GARCH/EWMA volatility forecasts, filtered historical simulation, extreme value theory for tails, Christoffersen independence test, portfolio-level VaR, and a stress-test scenario module.

## References

- Jarque, C. and Bera, A. (1987). A test for normality of observations and regression residuals.
- Kupiec, P. (1995). Techniques for verifying the accuracy of risk measurement models.
- Cornish, E. and Fisher, R. (1937). Moments and cumulants in the specification of distributions.
- Cont, R. (2001). Empirical properties of asset returns: stylized facts and statistical issues.
