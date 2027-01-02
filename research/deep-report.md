# Deep research report

- Runs analysed: **239**
- Candidates per run: ~142
- Cumulative candidates evaluated: **33,614**
- Window: 2026-10-20 00:41:09+00:00 -> 2027-01-02 07:56:50+00:00

## Is the search actually working?

- Train-vs-holdout rank correlation: **0.3861** (min 0.1793, max 0.612, over 239 runs)
- Verdict: **search is informative**

> A correlation near 0 means the backtest ranking carries no information about future performance - the search is noise. Above 0.3 means the search genuinely finds something.

## Strategy families

| family | mean holdout CAGR | median | mean DD | mean DSR | max DSR | times basic | times gate |
|---|---|---|---|---|---|---|---|
| `sma_trend` | 19.2% | 19.6% | -17.4% | 0.168 | 0.226 | 2629 | 0 |
| `sma_trend_vol_filter` | 16.8% | 17.2% | -9.6% | 0.155 | 0.607 | 7415 | 0 |
| `sma_trend_efficiency` | 13.1% | 13.8% | -14.1% | 0.281 | 0.504 | 3732 | 0 |
| `ema_trend_regime` | 11.0% | 11.0% | -10.9% | 0.079 | 0.243 | 1985 | 0 |
| `ema_trend` | 10.3% | 10.8% | -17.3% | 0.116 | 0.155 | 1404 | 0 |
| `sma_trend_slope` | 8.8% | 9.2% | -15.3% | 0.114 | 0.188 | 2629 | 0 |
| `sma_trend_fast_slow` | 7.3% | 7.9% | -16.6% | 0.142 | 0.235 | 2459 | 0 |
| `sma_trend_confirm` | 8.6% | 7.8% | -16.9% | 0.102 | 0.183 | 1759 | 0 |
| `donchian_trend` | 4.5% | 4.1% | -3.6% | 0.295 | 0.429 | 657 | 0 |
| `donchian_trend_vol_filter` | 3.2% | 2.8% | -2.4% | 0.064 | 0.311 | 492 | 0 |
| `aapl_scalp_reversion` | 0.0% | 0.0% | -0.0% | 0.000 | 0.002 | 0 | 0 |
| `aapl_scalp_trend` | -5.0% | -2.7% | -4.0% | 0.037 | 0.215 | 3 | 0 |
| `sma_trend_rsi_filter` | -5.2% | -5.7% | -16.8% | 0.036 | 0.097 | 3 | 0 |

## Consistent winners (positive in every run seen)

| strategy | runs | positive | mean holdout | worst holdout | mean DSR | assets+ |
|---|---|---|---|---|---|---|
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` | 239 | 239 | 31.3% | 21.5% | 0.489 | 8.9 |
| `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` | 239 | 239 | 30.0% | 21.7% | 0.231 | 9.6 |
| `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` | 239 | 239 | 28.2% | 13.7% | 0.496 | 9.5 |
| `sma_trend_period200` | 239 | 239 | 27.1% | 15.1% | 0.173 | 9.2 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` | 239 | 239 | 26.6% | 18.8% | 0.500 | 8.0 |
| `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct3.0` | 239 | 239 | 25.7% | 18.1% | 0.139 | 8.3 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct3.0` | 239 | 239 | 24.9% | 15.0% | 0.466 | 9.1 |
| `sma_trend_vol_filter_period300_vol_lookback30_vol_max_pct3.0` | 239 | 239 | 24.4% | 15.2% | 0.041 | 6.0 |
| `sma_trend_vol_filter_period100_vol_lookback30_vol_max_pct4.0` | 239 | 239 | 24.2% | 9.6% | 0.421 | 8.9 |
| `sma_trend_vol_filter_period250_vol_lookback30_vol_max_pct3.0` | 239 | 239 | 23.3% | 15.2% | 0.086 | 6.6 |

## Repeat overfits

| strategy | times | mean train | mean holdout |
|---|---|---|---|
| `sma_trend_fast_slow_slow_period250_fast_period10` | 226 | 6.3% | -3.9% |
| `sma_trend_slope_period150_slope_bars40` | 153 | 11.7% | -2.4% |
| `sma_trend_fast_slow_slow_period150_fast_period10` | 144 | 4.7% | -1.9% |
| `sma_trend_confirm_slow_period100_fast_period50` | 53 | 9.9% | -1.9% |
| `sma_trend_efficiency_period250_er_n20_er_min0.3` | 44 | 6.8% | -1.1% |
| `sma_trend_confirm_slow_period100_fast_period20` | 34 | 9.8% | -1.3% |
| `sma_trend_slope_period100_slope_bars10` | 33 | 12.7% | -1.4% |
| `ema_trend_fast50_slow300` | 29 | 8.0% | -1.9% |
| `sma_trend_confirm_slow_period150_fast_period50` | 27 | 11.8% | -1.0% |
| `sma_trend_fast_slow_slow_period250_fast_period50` | 26 | 11.1% | -1.4% |

## What to try next

- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct4.0` was positive in 239/239 runs (mean holdout 31.3%, worst 21.5%, mean DSR 0.489)
- KEEP: `sma_trend_vol_filter_period200_vol_lookback30_vol_max_pct3.0` was positive in 239/239 runs (mean holdout 30.0%, worst 21.7%, mean DSR 0.231)
- KEEP: `sma_trend_vol_filter_period175_vol_lookback30_vol_max_pct4.0` was positive in 239/239 runs (mean holdout 28.2%, worst 13.7%, mean DSR 0.496)
- KEEP: `sma_trend_period200` was positive in 239/239 runs (mean holdout 27.1%, worst 15.1%, mean DSR 0.173)
- KEEP: `sma_trend_vol_filter_period225_vol_lookback30_vol_max_pct4.0` was positive in 239/239 runs (mean holdout 26.6%, worst 18.8%, mean DSR 0.500)
- FAMILY `sma_trend` has the best median holdout CAGR (19.6%) - add more parameters to it
- FAMILY `sma_trend_vol_filter` has the best median holdout CAGR (17.2%) - add more parameters to it
- FAMILY `sma_trend_efficiency` has the best median holdout CAGR (13.8%) - add more parameters to it
- FAMILY `ema_trend_regime` has the best median holdout CAGR (11.0%) - add more parameters to it

