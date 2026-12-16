# Backtest results

The CSV files contain aggregate results from the recorded runs. Replays save their daily returns, forecasts and order attempts under the configured data root. The 52-day calendar covers 52 of the 91 calendar days from September through November.

| File | What it contains |
|---|---|
| [november_forward.csv](november_forward.csv) | Six policy and delay combinations for each November window, with P&L, fees, drawdown, daily Sharpe and fill counts |
| [november_forward_intervals.csv](november_forward_intervals.csv) | Paired 95% day-block intervals for the November windows |
| [forward_brier.csv](forward_brier.csv) | Probability scores for the frozen model and market midpoint on identical contracts |
| [forecast_and_fill_attribution.csv](forecast_and_fill_attribution.csv) | Forecast payouts, actual payouts, costs and break-even payout rates on executed trades |
| [november_fill_cohorts.csv](november_fill_cohorts.csv) | P&L on shared and strategy-specific fills |
| [november_edge_bands.csv](november_edge_bands.csv) | P&L and forecast errors by estimated edge band |
| [available_days_summary.csv](available_days_summary.csv) | Continuous-account results and standalone summaries for model-fit, validation, development, and inspected holdout dates |
| [monthly_returns.csv](monthly_returns.csv) | Months in the continuous replay, using each month's opening equity |
| [available_days_paired_intervals.csv](available_days_paired_intervals.csv) | Day-block comparison intervals for the revised rules |
| [retrospective_policy_comparisons.csv](retrospective_policy_comparisons.csv) | September budget, sizing and blending variants, plus the narrower entry band replayed on all three examined windows |

## September diagnostics

- A 50% blend of DeepLOB and the market midpoint improved the retrospective Brier score from 0.1566 to 0.1550 across 1,830 contracts.
- The 1–2.5-point estimated-edge band averaged 3.39¢ net per share across 297 executable five-share orders in the September diagnostic.

Return is net P&L divided by starting equity. Return on debit is net P&L divided by gross trading spend, including fees. Positive trade comparisons within inspected windows remain exploratory.
