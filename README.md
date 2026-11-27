# Stock Return Analysis & Risk Metrics

Python toolkit for analysing historical share returns (JSE or US equities): return distributions, volatility, drawdowns, Value at Risk, and formal tests of whether returns are normal.

**Stack:** Python · Pandas · NumPy · SciPy · Matplotlib

## What it does

| Area | Methods |
|---|---|
| Returns | Simple and log daily returns, annualised return / volatility / Sharpe |
| Volatility | Rolling 60-day annualised volatility (window configurable) |
| Dependence | Correlation matrix + heatmap |
| Drawdowns | Running-peak drawdown, maximum drawdown |
| VaR / CVaR | Historical, parametric (normal), Cornish-Fisher (skew/kurtosis adjusted), historical CVaR at 95% and 99% |
| VaR backtest | Rolling 500-day window, exception counts, Kupiec POF test |
| Normality | Skewness, excess kurtosis, Jarque-Bera, Shapiro-Wilk, Kolmogorov-Smirnov, Q-Q plot, Student-t fit |

## Quick start

```bash
git clone <your-repo-url>
cd stock-risk-analysis
pip install -r requirements.txt

# 1. Offline demo on simulated data (no internet needed)
python src/risk_analysis.py --demo

# 2. Live data (JSE tickers end in .JO)
python src/risk_analysis.py --tickers NPN.JO SBK.JO AGL.JO AAPL --start 2015-01-01

# 3. Your own CSV (first column = date, other columns = adjusted close prices)
python src/risk_analysis.py --csv data/prices.csv
```

Outputs are written to `figures/` (PNG charts) and `results/` (CSV/JSON tables).

## Repo layout

```
src/risk_analysis.py   # all analysis code
figures/               # generated charts
results/               # generated tables
REPORT.md              # research report
requirements.txt
```

## Key finding

On the bundled **simulated** demo data (fat-tailed and volatility-clustered by construction):

- Normality was rejected for every series (Jarque-Bera, Shapiro-Wilk, Kolmogorov-Smirnov), with excess kurtosis of 3.1 to 7.0.
- 99% parametric VaR was lower than historical VaR for all four stocks and was breached on 1.45% to 1.60% of days against an expected 1%. It failed the Kupiec test for two of four stocks.
- Historical 99% VaR stayed close to target (1.0% to 1.4% exceptions) and passed the Kupiec test for all four.

These figures test the pipeline; they are not market findings. Run the script on real JSE or US tickers to see whether the pattern holds. Full details are in `REPORT.md`.

## Caveats

- The `--demo` data is simulated and exists only to test the pipeline. Do not quote its numbers as market findings.
- Use dividend-adjusted prices. Results depend on the sample period, window length and tickers chosen.
- VaR is a one-day, single-asset measure, not a portfolio or stress-test result.
- Educational project, not investment advice.
