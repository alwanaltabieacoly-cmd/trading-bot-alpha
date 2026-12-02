# Deep research report

- Runs analysed: **151**
- Candidates per run: ~142
- Cumulative candidates evaluated: **21,118**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-12-02 04:42:18+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3747** (min 0.1793, max 0.612, over 151 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.3% | 19.7% | -17.1% | 0.168 | 0.226 | 1661 | 0 |
| `sma_trend_vol_filter` | 16.4% | 16.3% | -9.9% | 0.156 | 0.607 | 4911 | 0 |
| `sma_trend_efficiency` | 12.7% | 13.6% | -14.2% | 0.280 | 0.504 | 2324 | 0 |
| `ema_trend` | 10.0% | 10.5% | -16.7% | 0.116 | 0.155 | 877 | 0 |
| `ema_trend_regime` | 10.2% | 10.0% | -11.0% | 0.079 | 0.243 | 1297 | 0 |
| `sma_trend_fast_slow` | 7.4% | 8.0% | -16.4% | 0.142 | 0.235 | 1557 | 0 |
| `sma_trend_slope` | 7.6% | 7.6% | -15.2% | 0.114 | 0.188 | 1631 | 0 |
| `sma_trend_confirm` | 7.2% | 5.9% | -16.9% | 0.102 | 0.183 | 1058 | 0 |
| `donchian_trend` | 4.1% | 3.0% | -3.8% | 0.298 | 0.429 | 393 | 0 |
| `donchian_trend_vol_filter` | 2.7% | 2.6% | -2.6% | 0.071 | 0.311 | 316 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 151 | 151 | 30.9% | 24.7% | 0.483 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 151 | 151 | 29.0% | 22.9% | 0.224 | 9.9 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 151 | 151 | 28.2% | 21.2% | 0.494 | 9.2 |
| `sma_trend_period200` | 151 | 151 | 27.8% | 20.5% | 0.171 | 9.3 |
| `sma_trend_period50` | 151 | 151 | 26.4% | 13.2% | 0.201 | 8.5 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 151 | 151 | 26.3% | 19.6% | 0.494 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 151 | 151 | 25.2% | 17.2% | 0.478 | 9.6 |
| `sma_trend_period175` | 151 | 151 | 24.7% | 16.9% | 0.132 | 9.5 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 151 | 151 | 24.7% | 18.1% | 0.135 | 8.5 |
| `sma_trend_period225` | 151 | 151 | 23.2% | 16.2% | 0.167 | 8.5 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 138 | 6.5% | -3.3% |
| `sma_trend_slope_period150_slope_bars40` | 96 | 11.9% | -2.6% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 95 | 4.9% | -1.7% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 151/151 runs (mean holdout 30.9%, worst 24.7%, mean DSR 0.483)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 151/151 runs (mean holdout 29.0%, worst 22.9%, mean DSR 0.224)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 151/151 runs (mean holdout 28.2%, worst 21.2%, mean DSR 0.494)
- KEEP: `sma_trend_period200` was positive in 151/151 runs (mean holdout 27.8%, worst 20.5%, mean DSR 0.171)
- KEEP: `sma_trend_period50` was positive in 151/151 runs (mean holdout 26.4%, worst 13.2%, mean DSR 0.201)
- FAMILY `sma_trend` has the best median holdout CAGR (19.7%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (16.3%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.6%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.5%) - add more parameters to it

