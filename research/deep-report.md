# Deep research report

- Runs analysed: **179**
- Candidates per run: ~142
- Cumulative candidates evaluated: **25,094**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-17 02:34:23+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3822** (min 0.1793, max 0.612, over 179 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.6% | 20.2% | -17.1% | 0.168 | 0.226 | 1969 | 0 |
| `sma_trend_vol_filter` | 16.8% | 17.0% | -9.7% | 0.156 | 0.607 | 5749 | 0 |
| `sma_trend_efficiency` | 13.1% | 13.7% | -14.2% | 0.280 | 0.504 | 2772 | 0 |
| `ema_trend` | 10.4% | 10.9% | -16.8% | 0.116 | 0.155 | 1045 | 0 |
| `ema_trend_regime` | 10.7% | 10.7% | -10.8% | 0.079 | 0.243 | 1531 | 0 |
| `sma_trend_slope` | 8.1% | 8.6% | -15.1% | 0.114 | 0.188 | 1950 | 0 |
| `sma_trend_fast_slow` | 7.6% | 8.2% | -16.3% | 0.142 | 0.235 | 1855 | 0 |
| `sma_trend_confirm` | 7.9% | 6.7% | -16.8% | 0.102 | 0.183 | 1282 | 0 |
| `donchian_trend` | 4.4% | 3.8% | -3.8% | 0.297 | 0.429 | 477 | 0 |
| `donchian_trend_vol_filter` | 3.0% | 2.7% | -2.5% | 0.068 | 0.311 | 372 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 31.3% | 24.7% | 0.486 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 29.7% | 22.9% | 0.228 | 9.8 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 28.6% | 21.2% | 0.496 | 9.3 |
| `sma_trend_period200` | 179 | 179 | 27.9% | 20.5% | 0.172 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 179 | 179 | 26.8% | 19.6% | 0.497 | 8.4 |
| `sma_trend_period50` | 179 | 179 | 26.0% | 10.8% | 0.200 | 8.3 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 25.4% | 18.1% | 0.138 | 8.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 25.1% | 17.1% | 0.475 | 9.5 |
| `sma_trend_period175` | 179 | 179 | 24.6% | 16.9% | 0.133 | 9.5 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 179 | 179 | 23.6% | 15.2% | 0.040 | 6.0 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 166 | 6.4% | -3.4% |
| `sma_trend_slope_period150_slope_bars40` | 113 | 11.8% | -2.4% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 105 | 4.9% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 179/179 runs (mean holdout 31.3%, worst 24.7%, mean DSR 0.486)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 179/179 runs (mean holdout 29.7%, worst 22.9%, mean DSR 0.228)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 179/179 runs (mean holdout 28.6%, worst 21.2%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 179/179 runs (mean holdout 27.9%, worst 20.5%, mean DSR 0.172)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 179/179 runs (mean holdout 26.8%, worst 19.6%, mean DSR 0.497)
- FAMILY `sma_trend` has the best median holdout CAGR (20.2%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.0%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.9%) - add more parameters to it

