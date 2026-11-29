# Deep research report

- Runs analysed: **147**
- Candidates per run: ~142
- Cumulative candidates evaluated: **20,550**
- Window: 2026-10-20 00:41:09+00:00 -> 2026-11-29 21:52:40+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3739** (min 0.1793, max 0.612, over 147 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.2% | 19.6% | -17.1% | 0.168 | 0.226 | 1617 | 0 |
| `sma_trend_vol_filter` | 16.3% | 16.2% | -9.9% | 0.156 | 0.607 | 4787 | 0 |
| `sma_trend_efficiency` | 12.6% | 13.5% | -14.2% | 0.279 | 0.502 | 2260 | 0 |
| `ema_trend` | 10.0% | 10.5% | -16.7% | 0.116 | 0.155 | 853 | 0 |
| `ema_trend_regime` | 10.2% | 9.9% | -11.0% | 0.079 | 0.243 | 1263 | 0 |
| `sma_trend_fast_slow` | 7.3% | 8.0% | -16.4% | 0.142 | 0.234 | 1513 | 0 |
| `sma_trend_slope` | 7.6% | 7.5% | -15.2% | 0.114 | 0.187 | 1587 | 0 |
| `sma_trend_confirm` | 7.1% | 5.8% | -17.0% | 0.102 | 0.182 | 1026 | 0 |
| `donchian_trend` | 4.0% | 3.0% | -3.9% | 0.299 | 0.429 | 381 | 0 |
| `donchian_trend_vol_filter` | 2.7% | 2.5% | -2.7% | 0.071 | 0.311 | 308 | 0 |
| `aapl_scalp_reversion` | 0.1% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 147 | 147 | 30.8% | 24.7% | 0.482 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 147 | 147 | 28.9% | 22.9% | 0.223 | 9.9 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 147 | 147 | 28.2% | 21.2% | 0.494 | 9.2 |
| `sma_trend_period200` | 147 | 147 | 27.8% | 20.5% | 0.171 | 9.3 |
| `sma_trend_period50` | 147 | 147 | 26.3% | 13.2% | 0.201 | 8.5 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 147 | 147 | 26.2% | 19.6% | 0.493 | 8.5 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 147 | 147 | 25.1% | 17.2% | 0.478 | 9.6 |
| `sma_trend_period175` | 147 | 147 | 24.7% | 16.9% | 0.132 | 9.4 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 147 | 147 | 24.6% | 18.1% | 0.134 | 8.5 |
| `sma_trend_period225` | 147 | 147 | 23.2% | 16.2% | 0.167 | 8.5 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 134 | 6.5% | -3.3% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 95 | 4.9% | -1.7% |
| `sma_trend_slope_period150_slope_bars40` | 92 | 11.9% | -2.6% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 26 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 14 | 11.5% | -1.2% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 147/147 runs (mean holdout 30.8%, worst 24.7%, mean DSR 0.482)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 147/147 runs (mean holdout 28.9%, worst 22.9%, mean DSR 0.223)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 147/147 runs (mean holdout 28.2%, worst 21.2%, mean DSR 0.494)
- KEEP: `sma_trend_period200` was positive in 147/147 runs (mean holdout 27.8%, worst 20.5%, mean DSR 0.171)
- KEEP: `sma_trend_period50` was positive in 147/147 runs (mean holdout 26.3%, worst 13.2%, mean DSR 0.201)
- FAMILY `sma_trend` has the best median holdout CAGR (19.6%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (16.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.5%) - add more parameters to it
- FAMILY `ema_trend` has the best median holdout CAGR (10.5%) - add more parameters to it

