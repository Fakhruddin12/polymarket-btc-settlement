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

- The initial full-budget baseline lost $40.03. The original floor lost $404.39. Releasing the budget in four six-hour increments produced larger losses for both rules.
- A $15 order target lost $138.14 with the raw forecast. Adding a 50% midpoint blend improved Brier score from 0.1566 to 0.1550, while the equal-stake replay lost $190.00. The midpoint alone scored 0.1546. Both paired P&L intervals for the sizing and blending changes included zero.
- Among five-share executable candidates, the 1–2.5-point edge band earned 3.39¢ per share across 297 quotes. The 26 executable candidates in the 10-point-and-higher band lost 10.06¢ per share, with 14.20¢ per share predicted.
- The narrower rule with a 50¢ minimum ask made $163.39 on September 21–30, lost $53.35 on November 15–20 and lost $22.35 on November 21–30 with independent $1,000 accounts. Across the 52-day continuous replay, it lost $164.87. The all-period 95% interval for its difference versus baseline was −13.39¢ to +17.57¢ per decision.

Return is net P&L divided by starting equity. Return on debit is net P&L divided by gross trading spend, including fees. Positive trade comparisons within inspected windows remain exploratory.
