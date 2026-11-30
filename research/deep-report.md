# Deep research report

- Runs analysed: **148**
- Candidates per run: ~142
- Cumulative candidates evaluated: **20,692**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-11-30 03:34:27+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.374** (min 0.1793, max 0.612, over 148 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.2% | 19.7% | -17.1% | 0.168 | 0.226 | 1628 | 0 |
| `sma_trend_vol_filter` | 16.3% | 16.2% | -9.9% | 0.156 | 0.607 | 4818 | 0 |
| `sma_trend_efficiency` | 12.7% | 13.6% | -14.2% | 0.280 | 0.502 | 2276 | 0 |
| `ema_trend` | 10.0% | 10.5% | -16.7% | 0.116 | 0.155 | 859 | 0 |
| `ema_trend_regime` | 10.2% | 10.0% | -11.0% | 0.079 | 0.243 | 1271 | 0 |
| `sma_trend_fast_slow` | 7.4% | 8.0% | -16.4% | 0.142 | 0.234 | 1524 | 0 |
| `sma_trend_slope` | 7.6% | 7.5% | -15.2% | 0.114 | 0.187 | 1598 | 0 |
| `sma_trend_confirm` | 7.2% | 5.8% | -17.0% | 0.102 | 0.182 | 1034 | 0 |
| `donchian_trend` | 4.0% | 3.0% | -3.9% | 0.299 | 0.429 | 384 | 0 |
| `donchian_trend_vol_filter` | 2.7% | 2.6% | -2.7% | 0.071 | 0.311 | 310 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 148 | 148 | 30.8% | 24.7% | 0.482 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 148 | 148 | 29.0% | 22.9% | 0.224 | 9.9 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 148 | 148 | 28.2% | 21.2% | 0.494 | 9.2 |
| `sma_trend_period200` | 148 | 148 | 27.8% | 20.5% | 0.171 | 9.3 |
| `sma_trend_period50` | 148 | 148 | 26.3% | 13.2% | 0.201 | 8.5 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 148 | 148 | 26.2% | 19.6% | 0.493 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 148 | 148 | 25.1% | 17.2% | 0.478 | 9.6 |
| `sma_trend_period175` | 148 | 148 | 24.7% | 16.9% | 0.132 | 9.4 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 148 | 148 | 24.6% | 18.1% | 0.134 | 8.5 |
| `sma_trend_period225` | 148 | 148 | 23.1% | 16.2% | 0.167 | 8.5 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 135 | 6.5% | -3.3% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 95 | 4.9% | -1.7% |
| `sma_trend_slope_period150_slope_bars40` | 93 | 11.9% | -2.6% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 148/148 runs (mean holdout 30.8%, worst 24.7%, mean DSR 0.482)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 148/148 runs (mean holdout 29.0%, worst 22.9%, mean DSR 0.224)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 148/148 runs (mean holdout 28.2%, worst 21.2%, mean DSR 0.494)
- KEEP: `sma_trend_period200` was positive in 148/148 runs (mean holdout 27.8%, worst 20.5%, mean DSR 0.171)
- KEEP: `sma_trend_period50` was positive in 148/148 runs (mean holdout 26.3%, worst 13.2%, mean DSR 0.201)
- FAMILY `sma_trend` has the best median holdout CAGR (19.7%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (16.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.5%) - add more parameters to it

