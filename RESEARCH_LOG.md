# Research log (agentic-feed simulations and stress tests)

Market and model data only. Option prices in the research runner are Black-Scholes values from the VIX close on S&P 500 history, not historical option quotes or any account's fills. Exits are checked at daily closes. Resampled outcomes are not new observations. Nothing here is a forecast, a measured live edge or advice, and no result changes a trading rule by itself.

Records stored: 71; unique research runs: 37; paper-lab records: 70. Latest record session: 2026-12-11.

## Latest research run (holdout split)

Run key 190c7da612e4, code c639424, data through 2026-12-11. 27095 unique observations, 990048 resampled scenarios.

| rule | n | win rate | mean net | 95% interval | payoff | p05 | max DD at 10% |
|---|---|---|---|---|---|---|---|
| call_above_sma200 | 1183 | 28.4% | -6.4% | -9.7% to -4.0% | 1.57 | -34.8% | 69.0% |
| call_every_session | 1483 | 29.2% | -6.0% | -8.9% to -3.2% | 1.59 | -36.2% | 82.2% |
| cash | 0 | n/a | 0.0% | n/a | n/a | n/a | n/a |
| put_every_session | 1483 | 27.2% | -7.3% | -9.3% to -4.7% | 1.77 | -46.2% | 98.8% |
| put_vix_above_25 | 201 | 25.4% | -13.6% | -19.3% to -6.8% | 1.43 | -52.3% | 78.2% |

Tail stress (TAIL_STRESS_SYNTHETIC: IV x1.6, overnight gap -7.0%): call_every_session mean -60.7%, p05 -81.4%; put_every_session mean 259.5%, p05 142.5%.

## Rule-level risk simulation

| rule set | assumed win rate | breakeven | expected per trade | P(brake) |
|---|---|---|---|---|
| size_score_8 | 30% | 43.1% | -0.65% | 100% |
| size_score_8 | 35% | 43.1% | -0.40% | 100% |
| size_score_8 | 40% | 43.1% | -0.15% | 100% |
| size_score_9_10 | 30% | 43.1% | -0.97% | 100% |
| size_score_9_10 | 35% | 43.1% | -0.60% | 100% |
| size_score_9_10 | 40% | 43.1% | -0.23% | 100% |

## Volatility context

VIX 23.25, 20-day realized 27.85, VIX/RV20 0.83, VRP -4.60 vol points, VIX percentile (252d) 85.7, term 3m/1m 1.042, v0 regime neutral (unvalidated).

## Paper lab ($10,000 paper account, cost scenarios; modeled options)

1000000 synthetic trade draws (bounded at one million). Whole ATM SPY contracts affordable: 0 at 10% size, 0 at 15% size (premium about $1891.67).

| rule / scenario | holdout n | win rate | mean net | 95% interval |
|---|---|---|---|---|
| call_above_sma200/liquid | 1183 | 32.2% | -2.9% | -6.2% to 0.8% |
| call_above_sma200/stressed | 1183 | 20.3% | -11.1% | -13.8% to -8.2% |
| call_above_sma200/typical | 1183 | 31.4% | -3.9% | -7.2% to 0.2% |
| call_above_sma200/wide | 1183 | 27.6% | -6.6% | -9.8% to -2.9% |
| call_every_session/liquid | 1483 | 33.1% | -2.3% | -4.6% to 1.3% |
| call_every_session/stressed | 1483 | 21.3% | -11.1% | -13.3% to -8.9% |
| call_every_session/typical | 1483 | 31.8% | -3.4% | -6.0% to 0.1% |
| call_every_session/wide | 1483 | 27.7% | -6.3% | -8.8% to -3.9% |

## Trend (one row per unique research run, newest last)

| session | call above SMA200 mean | its win rate | put every session mean | breakeven (size 10%) | VIX | VRP |
|---|---|---|---|---|---|---|
| 2026-11-04 | -6.1% | 28.9% | -7.6% | 43.1% | 20.83 | 9.46 |
| 2026-11-05 | -6.1% | 28.8% | -7.5% | 43.1% | 16.61 | 3.69 |
| 2026-11-06 | -6.1% | 28.8% | -7.6% | 43.1% | 28.18 | 7.96 |
| 2026-11-09 | -6.1% | 28.8% | -7.6% | 43.1% | 25.64 | 5.56 |
| 2026-11-10 | -6.2% | 28.8% | -7.6% | 43.1% | 19.92 | -2.19 |
| 2026-11-11 | -6.2% | 28.7% | -7.6% | 43.1% | 19.46 | -2.66 |
| 2026-11-12 | -6.2% | 28.7% | -7.5% | 43.1% | 17.49 | -4.94 |
| 2026-11-13 | -6.2% | 28.7% | -7.5% | 43.1% | 18.70 | -3.70 |
| 2026-11-16 | -6.3% | 28.7% | -7.5% | 43.1% | 19.30 | -2.83 |
| 2026-11-17 | -6.3% | 28.6% | -7.6% | 43.1% | 22.91 | -0.10 |
| 2026-11-18 | -6.3% | 28.6% | -7.6% | 43.1% | 25.46 | 2.33 |
| 2026-11-19 | -6.3% | 28.6% | -7.5% | 43.1% | 24.56 | 1.63 |
| 2026-11-20 | -6.3% | 28.6% | -7.5% | 43.1% | 28.44 | 4.89 |
| 2026-11-20 | -6.3% | 28.5% | -7.5% | 43.1% | 35.89 | 9.36 |
| 2026-11-23 | -6.3% | 28.5% | -7.5% | 43.1% | 35.89 | 9.36 |
| 2026-11-24 | -6.4% | 28.5% | -7.5% | 43.1% | 26.62 | -5.34 |
| 2026-11-25 | -6.4% | 28.5% | -7.5% | 43.1% | 26.36 | -5.43 |
| 2026-11-27 | -6.4% | 28.5% | -7.5% | 43.1% | 26.80 | -4.91 |
| 2026-11-30 | -6.4% | 28.4% | -7.4% | 43.1% | 23.81 | -8.66 |
| 2026-11-30 | -6.4% | 28.4% | -7.4% | 43.1% | 21.96 | -10.13 |
| 2026-12-01 | -6.4% | 28.4% | -7.3% | 43.1% | 19.26 | -12.97 |
| 2026-12-02 | -6.4% | 28.4% | -7.3% | 43.1% | 18.38 | -13.81 |
| 2026-12-04 | -6.4% | 28.4% | -7.3% | 43.1% | 18.46 | -13.12 |
| 2026-12-04 | -6.4% | 28.4% | -7.2% | 43.1% | 21.67 | -6.13 |
| 2026-12-07 | -6.4% | 28.4% | -7.2% | 43.1% | 21.67 | -6.09 |
| 2026-12-08 | -6.4% | 28.4% | -7.2% | 43.1% | 23.26 | -3.22 |
| 2026-12-09 | -6.4% | 28.4% | -7.3% | 43.1% | 21.83 | -4.76 |
| 2026-12-09 | -6.4% | 28.4% | -7.3% | 43.1% | 20.73 | -5.29 |
| 2026-12-10 | -6.4% | 28.4% | -7.3% | 43.1% | 26.23 | -1.53 |
| 2026-12-11 | -6.4% | 28.4% | -7.3% | 43.1% | 23.25 | -4.60 |
