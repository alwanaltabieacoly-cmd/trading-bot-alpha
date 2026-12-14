# Deep research report

- Runs analysed: **174**
- Candidates per run: ~142
- Cumulative candidates evaluated: **24,384**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-14 06:33:56+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3823** (min 0.1793, max 0.612, over 174 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.7% | 20.3% | -17.0% | 0.168 | 0.226 | 1914 | 0 |
| `sma_trend_vol_filter` | 16.8% | 16.9% | -9.8% | 0.156 | 0.607 | 5613 | 0 |
| `sma_trend_efficiency` | 13.1% | 13.7% | -14.2% | 0.280 | 0.504 | 2692 | 0 |
| `ema_trend` | 10.5% | 10.9% | -16.7% | 0.116 | 0.155 | 1015 | 0 |
| `ema_trend_regime` | 10.7% | 10.6% | -10.8% | 0.079 | 0.243 | 1491 | 0 |
| `sma_trend_slope` | 8.1% | 8.5% | -15.1% | 0.114 | 0.188 | 1895 | 0 |
| `sma_trend_fast_slow` | 7.6% | 8.2% | -16.3% | 0.142 | 0.235 | 1805 | 0 |
| `sma_trend_confirm` | 7.8% | 6.6% | -16.8% | 0.102 | 0.183 | 1242 | 0 |
| `donchian_trend` | 4.4% | 3.7% | -3.8% | 0.297 | 0.429 | 462 | 0 |
| `donchian_trend_vol_filter` | 3.0% | 2.7% | -2.6% | 0.068 | 0.311 | 362 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 174 | 174 | 31.4% | 24.7% | 0.486 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 174 | 174 | 29.7% | 22.9% | 0.228 | 9.9 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 174 | 174 | 28.7% | 21.2% | 0.496 | 9.3 |
| `sma_trend_period200` | 174 | 174 | 28.0% | 20.5% | 0.172 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 174 | 174 | 26.8% | 19.6% | 0.497 | 8.4 |
| `sma_trend_period50` | 174 | 174 | 26.3% | 10.8% | 0.200 | 8.4 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 174 | 174 | 25.3% | 18.1% | 0.137 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 174 | 174 | 25.2% | 17.1% | 0.476 | 9.6 |
| `sma_trend_period175` | 174 | 174 | 24.7% | 16.9% | 0.133 | 9.5 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 174 | 174 | 23.6% | 15.2% | 0.040 | 6.0 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 161 | 6.4% | -3.4% |
| `sma_trend_slope_period150_slope_bars40` | 108 | 11.8% | -2.4% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 100 | 4.9% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 174/174 runs (mean holdout 31.4%, worst 24.7%, mean DSR 0.486)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 174/174 runs (mean holdout 29.7%, worst 22.9%, mean DSR 0.228)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 174/174 runs (mean holdout 28.7%, worst 21.2%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 174/174 runs (mean holdout 28.0%, worst 20.5%, mean DSR 0.172)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 174/174 runs (mean holdout 26.8%, worst 19.6%, mean DSR 0.497)
- FAMILY `sma_trend` has the best median holdout CAGR (20.3%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (16.9%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.9%) - add more parameters to it

