# Portfolio Value-at-Risk (VaR) in Python

A self-study project that estimates the 1-day 99% Value-at-Risk of a multi-asset ETF portfolio with three standard methods and backtests the results.

## Portfolio
| Asset | Ticker | Weight |
|---|---|---|
| S&P 500 | SPY | 40% |
| Nasdaq-100 | QQQ | 20% |
| Long-term U.S. Treasuries | TLT | 25% |
| Gold | GLD | 15% |

Notional: USD 1,000,000 · Data: daily prices from Yahoo Finance (2015 onward)

## What the notebook does
1. **Historical VaR**: 1st percentile of actual daily portfolio returns
2. **Parametric VaR**: variance-covariance method under a normal distribution
3. **Monte Carlo VaR**: 100,000 correlated scenarios generated with a Cholesky decomposition
4. **Expected Shortfall**: average loss beyond VaR for each method
5. **Rolling backtest**: 250-day rolling VaR compared with next-day returns, evaluated with the Kupiec POF test and Basel traffic-light zones

## Key takeaway
Real returns have fatter tails than the normal distribution, so the parametric and Monte Carlo (normal) estimates tend to understate tail risk compared with historical VaR. The backtest checks whether each model's exception rate is consistent with 1%. See section 8 of the notebook for the figures.

## How to run
Open `VaR_Backtest.ipynb` in Google Colab and select **Runtime → Run all**. Tickers, weights, dates and confidence level can be changed in the setup cell.

## Tools
Python · pandas · NumPy · SciPy · Matplotlib · yfinance

## Next steps
- EWMA (RiskMetrics) volatility
- Student-t Monte Carlo
- Christoffersen independence test
- JPY assets with USD/JPY currency risk
