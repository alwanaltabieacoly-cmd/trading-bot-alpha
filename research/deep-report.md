# Deep research report

- Runs analysed: **225**
- Candidates per run: ~142
- Cumulative candidates evaluated: **31,626**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-29 03:48:49+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3901** (min 0.1793, max 0.612, over 225 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.5% | 20.0% | -17.4% | 0.168 | 0.226 | 2475 | 0 |
| `sma_trend_vol_filter` | 17.0% | 17.2% | -9.6% | 0.155 | 0.607 | 7021 | 0 |
| `sma_trend_efficiency` | 13.3% | 13.9% | -14.1% | 0.281 | 0.504 | 3508 | 0 |
| `ema_trend_regime` | 11.1% | 11.0% | -10.9% | 0.079 | 0.243 | 1879 | 0 |
| `ema_trend` | 10.5% | 10.9% | -17.2% | 0.116 | 0.155 | 1321 | 0 |
| `sma_trend_slope` | 8.8% | 9.3% | -15.2% | 0.114 | 0.188 | 2476 | 0 |
| `sma_trend_fast_slow` | 7.5% | 8.2% | -16.5% | 0.142 | 0.235 | 2332 | 0 |
| `sma_trend_confirm` | 8.6% | 7.8% | -16.9% | 0.102 | 0.183 | 1650 | 0 |
| `donchian_trend` | 4.5% | 4.1% | -3.6% | 0.295 | 0.429 | 615 | 0 |
| `donchian_trend_vol_filter` | 3.1% | 2.8% | -2.4% | 0.065 | 0.311 | 464 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 31.5% | 24.7% | 0.488 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 30.2% | 22.9% | 0.229 | 9.7 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 28.7% | 21.2% | 0.496 | 9.5 |
| `sma_trend_period200` | 225 | 225 | 27.4% | 20.5% | 0.173 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 26.9% | 19.6% | 0.499 | 8.1 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 25.9% | 18.1% | 0.138 | 8.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 25.2% | 17.1% | 0.468 | 9.2 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 225 | 225 | 24.4% | 15.2% | 0.040 | 6.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 225 | 225 | 24.3% | 9.6% | 0.425 | 8.9 |
| `sma_trend_period50` | 225 | 225 | 24.1% | 10.8% | 0.198 | 7.9 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 212 | 6.4% | -3.8% |
| `sma_trend_slope_period150_slope_bars40` | 139 | 11.7% | -2.2% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 130 | 4.7% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 225/225 runs (mean holdout 31.5%, worst 24.7%, mean DSR 0.488)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 225/225 runs (mean holdout 30.2%, worst 22.9%, mean DSR 0.229)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 225/225 runs (mean holdout 28.7%, worst 21.2%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 225/225 runs (mean holdout 27.4%, worst 20.5%, mean DSR 0.173)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 225/225 runs (mean holdout 26.9%, worst 19.6%, mean DSR 0.499)
- FAMILY `sma_trend` has the best median holdout CAGR (20.0%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.9%) - add more parameters to it
- FAMILY `ema_trend_regime` has the best median holdout CAGR (11.0%) - add more parameters to it

