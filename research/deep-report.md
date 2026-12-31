# Deep research report

- Runs analysed: **232**
- Candidates per run: ~142
- Cumulative candidates evaluated: **32,620**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-31 06:49:10+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3883** (min 0.1793, max 0.612, over 232 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.4% | 19.8% | -17.4% | 0.168 | 0.226 | 2552 | 0 |
| `sma_trend_vol_filter` | 16.9% | 17.2% | -9.6% | 0.155 | 0.607 | 7217 | 0 |
| `sma_trend_efficiency` | 13.2% | 13.9% | -14.1% | 0.281 | 0.504 | 3620 | 0 |
| `ema_trend_regime` | 11.0% | 11.0% | -10.9% | 0.079 | 0.243 | 1929 | 0 |
| `ema_trend` | 10.4% | 10.9% | -17.3% | 0.116 | 0.155 | 1363 | 0 |
| `sma_trend_slope` | 8.8% | 9.3% | -15.2% | 0.114 | 0.188 | 2553 | 0 |
| `sma_trend_fast_slow` | 7.4% | 8.1% | -16.5% | 0.142 | 0.235 | 2397 | 0 |
| `sma_trend_confirm` | 8.6% | 7.8% | -16.9% | 0.102 | 0.183 | 1706 | 0 |
| `donchian_trend` | 4.5% | 4.1% | -3.6% | 0.295 | 0.429 | 636 | 0 |
| `donchian_trend_vol_filter` | 3.2% | 2.8% | -2.4% | 0.064 | 0.311 | 478 | 0 |
| `aapl_scalp_reversion` | 0.0% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 232 | 232 | 31.4% | 24.7% | 0.488 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 232 | 232 | 30.2% | 22.9% | 0.230 | 9.7 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 232 | 232 | 28.5% | 18.4% | 0.496 | 9.5 |
| `sma_trend_period200` | 232 | 232 | 27.3% | 20.5% | 0.173 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 232 | 232 | 26.8% | 19.6% | 0.499 | 8.1 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 232 | 232 | 25.8% | 18.1% | 0.139 | 8.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 232 | 232 | 25.1% | 17.1% | 0.467 | 9.2 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 232 | 232 | 24.4% | 15.2% | 0.040 | 6.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 232 | 232 | 24.3% | 9.6% | 0.423 | 8.9 |
| `sma_trend_period50` | 232 | 232 | 23.7% | 9.5% | 0.198 | 7.8 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 219 | 6.3% | -3.9% |
| `sma_trend_slope_period150_slope_bars40` | 146 | 11.7% | -2.3% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 137 | 4.7% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 19 | 11.2% | -1.4% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 232/232 runs (mean holdout 31.4%, worst 24.7%, mean DSR 0.488)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 232/232 runs (mean holdout 30.2%, worst 22.9%, mean DSR 0.230)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 232/232 runs (mean holdout 28.5%, worst 18.4%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 232/232 runs (mean holdout 27.3%, worst 20.5%, mean DSR 0.173)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 232/232 runs (mean holdout 26.8%, worst 19.6%, mean DSR 0.499)
- FAMILY `sma_trend` has the best median holdout CAGR (19.8%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.9%) - add more parameters to it
- FAMILY `ema_trend_regime` has the best median holdout CAGR (11.0%) - add more parameters to it

