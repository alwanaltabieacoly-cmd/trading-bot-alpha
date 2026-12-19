# Deep research report

- Runs analysed: **187**
- Candidates per run: ~142
- Cumulative candidates evaluated: **26,230**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-19 00:42:27+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3819** (min 0.1793, max 0.612, over 187 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.5% | 20.0% | -17.1% | 0.168 | 0.226 | 2057 | 0 |
| `sma_trend_vol_filter` | 16.8% | 17.0% | -9.7% | 0.156 | 0.607 | 5965 | 0 |
| `sma_trend_efficiency` | 13.2% | 13.7% | -14.1% | 0.280 | 0.504 | 2900 | 0 |
| `ema_trend` | 10.4% | 10.9% | -16.9% | 0.116 | 0.155 | 1093 | 0 |
| `ema_trend_regime` | 10.8% | 10.7% | -10.9% | 0.080 | 0.243 | 1595 | 0 |
| `sma_trend_slope` | 8.1% | 8.7% | -15.2% | 0.114 | 0.188 | 2038 | 0 |
| `sma_trend_fast_slow` | 7.5% | 8.2% | -16.4% | 0.142 | 0.235 | 1935 | 0 |
| `sma_trend_confirm` | 7.9% | 6.7% | -16.8% | 0.102 | 0.183 | 1346 | 0 |
| `donchian_trend` | 4.4% | 4.0% | -3.7% | 0.296 | 0.429 | 501 | 0 |
| `donchian_trend_vol_filter` | 3.0% | 2.7% | -2.5% | 0.067 | 0.311 | 388 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 187 | 187 | 31.3% | 24.7% | 0.487 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 187 | 187 | 29.7% | 22.9% | 0.229 | 9.8 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 187 | 187 | 28.6% | 21.2% | 0.496 | 9.4 |
| `sma_trend_period200` | 187 | 187 | 27.7% | 20.5% | 0.172 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 187 | 187 | 26.8% | 19.6% | 0.498 | 8.3 |
| `sma_trend_period50` | 187 | 187 | 25.5% | 10.8% | 0.200 | 8.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 187 | 187 | 25.4% | 18.1% | 0.138 | 8.4 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 187 | 187 | 25.0% | 17.1% | 0.475 | 9.5 |
| `sma_trend_period175` | 187 | 187 | 24.4% | 16.9% | 0.133 | 9.5 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 187 | 187 | 23.7% | 15.2% | 0.040 | 6.0 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 174 | 6.4% | -3.6% |
| `sma_trend_slope_period150_slope_bars40` | 121 | 11.8% | -2.4% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 113 | 4.8% | -1.8% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 187/187 runs (mean holdout 31.3%, worst 24.7%, mean DSR 0.487)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 187/187 runs (mean holdout 29.7%, worst 22.9%, mean DSR 0.229)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 187/187 runs (mean holdout 28.6%, worst 21.2%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 187/187 runs (mean holdout 27.7%, worst 20.5%, mean DSR 0.172)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 187/187 runs (mean holdout 26.8%, worst 19.6%, mean DSR 0.498)
- FAMILY `sma_trend` has the best median holdout CAGR (20.0%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.0%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.7%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.9%) - add more parameters to it

