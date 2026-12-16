# Bitcoin Prediction Market Forecasting and Backtesting

Can Bitcoin order-book data help predict how a five-minute Polymarket contract settles? This project rebuilds the Up and Down books from WebSocket messages, trains a DeepLOB-style settlement forecaster, and tests whether its estimated edge survives trading fees, execution delay and limits on displayed liquidity.

## What the model sees

The model estimates the probability of an Up settlement. It combines 15 consecutive one-second observations of the order book, BTC reference prices and volume features. The order-book input preserves up to ten levels per side and uses presence flags for missing levels. The CNN learns how price and size patterns vary across levels, and the LSTM summarizes how those patterns evolve. The model trains on four forecast horizons. The trading study takes one decision per contract, 180 seconds before expiry.

States are built in receive-time order. Reference observations and trades enter when received, and missing book intervals break the history. Gamma provides the token mappings and verified final payouts. Book midpoints serve as a probability benchmark. The experiment uses a chronological October 20–November 8 training split and November 9–14 validation split. Scaling statistics come from the training split.

## Trading replay

At the decision time, each side's estimated edge is its predicted payout probability minus the ask and modeled fee per share. The baseline considers positive estimated edges. The entry floor requires at least 2.5 percentage points. The simulator places one order on the side with the larger edge, checks the recorded ask and displayed depth after the delay, and holds filled positions to settlement. Cash stays in the account across contracts.

The primary replay uses a one-second delay, tests two seconds for sensitivity, starts with $1,000, caps each entry at $25 and limits daily gross spending to $1,000. It models the fee as `0.07 × shares × price × (1 − price)`. Fees use the specified scenario, and fills are simulated from book snapshots. Queue position and market impact are outside the simulation. The account credits payouts at scheduled expiry. Drawdown is measured on settlement equity. Sharpe is daily and unannualized.

## Results

In the November 15–20, 2026 development backtest, the model generated 1,098 eligible decisions. The 2.5-point entry floor produced 188 simulated fills and earned **$236.50 net (23.65%)** on $1,000 of simulated starting capital, after $82.32 in modeled fees.

| Development rule | Fills | Net P&L | Return | Daily Sharpe | Max drawdown |
|---|---:|---:|---:|---:|---:|
| Baseline | 385 | $98.00 | 9.80% | 0.198 | 22.27% |
| 2.5-point floor | 188 | $236.50 | 23.65% | 0.675 | 18.93% |

These figures describe the six-day development window. The [results index](results/README.md) links the recorded runs by period and configuration, including fee and latency sensitivity.

## Reproduce the study

1. Install the listed dependencies in a Python environment with Jupyter.

   ```sh
   python -m pip install -r requirements.txt
   ```

2. Open [DeepLOB_Data_Preparation.ipynb](DeepLOB_Data_Preparation.ipynb). It writes to `data_local/` by default. Set `POLYMARKET_DATA_ROOT` before opening Jupyter to use a drive with more space.
3. Run the two preparation cells. Start with the default one-day preflight and enter a Hugging Face read token when prompted. Then set the desired UTC date range and switch off preflight to download and replay the books. Prepare October 20–November 30 for the main study. Prepare September 21–30 for the optional retrospective sections. Raw data is several GB per day and preparation can take time. Existing files are reused.
4. Run the two training cells in a fresh kernel to create the 15-second model and its scaling file. Run the November replay twice, once per window. Saved checkpoint files from the original study are unavailable in this repository, so retraining can produce slightly different forecasts and results.

The repository includes aggregate outputs transcribed from the original runs. The notebook writes fresh daily results and trade ledgers locally. Training and replay outputs stay in the local data directory.

## Data and references

- [Polydata5 Polymarket WebSocket archive](https://huggingface.co/datasets/polydata5/polymarket-updown-5m-ws/tree/70f13325c55348e30b240a348db4e2dcc35afd4a) for order books, trades and Chainlink reference streams.
- [Polymarket Gamma API](https://gamma-api.polymarket.com) for market metadata and settlement labels.
- [Binance Public Data](https://data.binance.vision/) for one-second BTCUSDT volume.
- [DeepLOB, Zhang, Zohren and Roberts](https://arxiv.org/abs/1808.03668) for the CNN–LSTM architecture that inspired the model.
