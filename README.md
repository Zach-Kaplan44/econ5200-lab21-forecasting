# econ5200-lab21-forecasting
# Forecasting CPI and Market Volatility

## Objective

I checked and repaired an analyst's ARIMA forecast of U.S. CPI, modeled daily S&P 500 volatility, and built a backtest to compare forecasting models on the same terms.

## Methodology

- Used monthly U.S. CPI (FRED series CPIAUCNS) from 2000 through June 2026 and went through the analyst's ARIMA forecast step by step.
- Reran the ADF test. The analyst had read the decision backwards. With a p-value of 0.9571, the test does not reject a unit root, so CPI should have been differenced. Because CPI was treated as stationary, d was set to 0, and the AR terms were pushed to the edge of what a stationary model allows (ar.L1 + ar.L2 ≈ 1).
- Rechecked the Ljung-Box test. The analyst's test included each model's first residual, which is January 2000's CPI level minus a starting guess. That one huge value hid real autocorrelation, so both the analyst's model and a random walk passed with p = 1.0000. I reran the test without that first residual.
- Added the seasonality that the original model left out.
- Fitted a GARCH(1,1) model to daily S&P 500 returns from 2000 to 2024 and calculated the half-life of a volatility shock.
- Wrote an expanding-window backtest over eleven forecast origins and scored each model with mean MASE. I put the backtest code in a module, `forecast_evaluation.py`.
- Compared three models in the backtest: seasonal naive, ARIMA(2,1,1), and SARIMA.

## Key Findings

- The original CPI forecast had three separate problems: a flipped ADF decision, a Ljung-Box check that couldn't fail, and no seasonality. Without seasonality, it forecast nearly the same monthly change for every month of the year. That made it too low in the early months and too high in the late ones.
- After the repair, the Ljung-Box p-values are 0.0144 at lag 12 and 0.0183 at lag 24. Now that the test can actually detect autocorrelation, it shows that some is still left in the residuals, so the model can be improved further.
- In the S&P 500 data, a volatility shock has a half-life of 39.5 trading days. In other words, it takes 39.5 trading days for half of a shock's effect on volatility to fade.
- In the backtest, SARIMA had the lowest mean MASE (0.4719). ARIMA(2,1,1) came next (0.6178), and seasonal naive was last (1.6324).
