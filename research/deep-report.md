# Deep research report

- Runs analysed: **195**
- Candidates per run: ~142
- Cumulative candidates evaluated: **27,366**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-20 20:11:59+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3817** (min 0.1793, max 0.612, over 195 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.4% | 19.8% | -17.2% | 0.168 | 0.226 | 2145 | 0 |
| `sma_trend_vol_filter` | 16.8% | 17.1% | -9.7% | 0.156 | 0.607 | 6181 | 0 |
| `sma_trend_efficiency` | 13.2% | 13.8% | -14.1% | 0.281 | 0.504 | 3028 | 0 |
| `ema_trend` | 10.3% | 10.9% | -17.0% | 0.116 | 0.155 | 1141 | 0 |
| `ema_trend_regime` | 10.8% | 10.8% | -10.9% | 0.080 | 0.243 | 1659 | 0 |
| `sma_trend_slope` | 8.2% | 8.8% | -15.2% | 0.114 | 0.188 | 2126 | 0 |
| `sma_trend_fast_slow` | 7.5% | 8.2% | -16.4% | 0.142 | 0.235 | 2015 | 0 |
| `sma_trend_confirm` | 8.0% | 6.8% | -16.9% | 0.102 | 0.183 | 1410 | 0 |
| `donchian_trend` | 4.4% | 4.0% | -3.7% | 0.296 | 0.429 | 525 | 0 |
| `donchian_trend_vol_filter` | 3.1% | 2.7% | -2.5% | 0.067 | 0.311 | 404 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 195 | 195 | 31.2% | 24.7% | 0.488 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 195 | 195 | 29.7% | 22.9% | 0.230 | 9.8 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 195 | 195 | 28.6% | 21.2% | 0.497 | 9.4 |
| `sma_trend_period200` | 195 | 195 | 27.5% | 20.5% | 0.173 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 195 | 195 | 26.7% | 19.6% | 0.499 | 8.3 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 195 | 195 | 25.5% | 18.1% | 0.139 | 8.4 |
| `sma_trend_period50` | 195 | 195 | 25.1% | 10.8% | 0.199 | 8.1 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 195 | 195 | 24.9% | 17.1% | 0.474 | 9.4 |
| `sma_trend_period175` | 195 | 195 | 24.3% | 16.9% | 0.133 | 9.4 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 195 | 195 | 23.8% | 15.2% | 0.041 | 6.0 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 182 | 6.4% | -3.7% |
| `sma_trend_slope_period150_slope_bars40` | 129 | 11.7% | -2.3% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 121 | 4.8% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 195/195 runs (mean holdout 31.2%, worst 24.7%, mean DSR 0.488)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 195/195 runs (mean holdout 29.7%, worst 22.9%, mean DSR 0.230)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 195/195 runs (mean holdout 28.6%, worst 21.2%, mean DSR 0.497)
- KEEP: `sma_trend_period200` was positive in 195/195 runs (mean holdout 27.5%, worst 20.5%, mean DSR 0.173)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 195/195 runs (mean holdout 26.7%, worst 19.6%, mean DSR 0.499)
- FAMILY `sma_trend` has the best median holdout CAGR (19.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.1%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.8%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.9%) - add more parameters to it

