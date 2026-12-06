# Deep research report

- Runs analysed: **161**
- Candidates per run: ~142
- Cumulative candidates evaluated: **22,538**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-06 21:59:25+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3781** (min 0.1793, max 0.612, over 161 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.5% | 20.2% | -17.0% | 0.168 | 0.226 | 1771 | 0 |
| `sma_trend_vol_filter` | 16.6% | 16.5% | -9.8% | 0.157 | 0.607 | 5221 | 0 |
| `sma_trend_efficiency` | 12.9% | 13.7% | -14.2% | 0.280 | 0.504 | 2484 | 0 |
| `ema_trend` | 10.3% | 10.7% | -16.7% | 0.116 | 0.155 | 937 | 0 |
| `ema_trend_regime` | 10.5% | 10.4% | -10.9% | 0.079 | 0.243 | 1387 | 0 |
| `sma_trend_slope` | 7.8% | 8.1% | -15.1% | 0.114 | 0.188 | 1744 | 0 |
| `sma_trend_fast_slow` | 7.5% | 8.1% | -16.3% | 0.142 | 0.235 | 1667 | 0 |
| `sma_trend_confirm` | 7.5% | 6.2% | -16.9% | 0.102 | 0.183 | 1138 | 0 |
| `donchian_trend` | 4.2% | 3.5% | -3.8% | 0.298 | 0.429 | 423 | 0 |
| `donchian_trend_vol_filter` | 2.9% | 2.6% | -2.6% | 0.070 | 0.311 | 336 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 31.1% | 24.7% | 0.485 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 161 | 161 | 29.4% | 22.9% | 0.227 | 9.9 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 28.4% | 21.2% | 0.496 | 9.3 |
| `sma_trend_period200` | 161 | 161 | 27.9% | 20.5% | 0.172 | 9.3 |
| `sma_trend_period50` | 161 | 161 | 26.6% | 13.2% | 0.201 | 8.4 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 161 | 161 | 26.6% | 19.6% | 0.496 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 161 | 161 | 25.3% | 17.2% | 0.478 | 9.6 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 161 | 161 | 25.0% | 18.1% | 0.137 | 8.5 |
| `sma_trend_period175` | 161 | 161 | 24.7% | 16.9% | 0.133 | 9.5 |
| `sma_trend_period225` | 161 | 161 | 23.3% | 16.2% | 0.168 | 8.4 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 148 | 6.5% | -3.3% |
| `sma_trend_slope_period150_slope_bars40` | 103 | 11.9% | -2.4% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 95 | 4.9% | -1.7% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 161/161 runs (mean holdout 31.1%, worst 24.7%, mean DSR 0.485)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 161/161 runs (mean holdout 29.4%, worst 22.9%, mean DSR 0.227)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 161/161 runs (mean holdout 28.4%, worst 21.2%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 161/161 runs (mean holdout 27.9%, worst 20.5%, mean DSR 0.172)
- KEEP: `sma_trend_period50` was positive in 161/161 runs (mean holdout 26.6%, worst 13.2%, mean DSR 0.201)
- FAMILY `sma_trend` has the best median holdout CAGR (20.2%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (16.5%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.7%) - add more parameters to it

