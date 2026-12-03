<p align="center"><img src="docs/diagrams/banner.svg" alt="agentic-feed. Frozen rules, public tools, and a written record of every paper trade. Paper trading only. No real orders." width="100%"></p>

# agentic-feed

**The public window into Agentic Lab: a research system that tests trading rules on paper accounts, under limits written down before any trade, with every result kept on record.** This repository publishes a market-data feed and explains how the system is built. The engine, strategies, rules, limits and results live in a private repository.

**Paper trading only. No AI places a real order. Real trading stays off until the go-live gates pass.**

[![ci](https://github.com/jaffershashimi/agentic-feed/actions/workflows/ci.yml/badge.svg)](https://github.com/jaffershashimi/agentic-feed/actions/workflows/ci.yml)
[![publish-feed](https://github.com/jaffershashimi/agentic-feed/actions/workflows/publish.yml/badge.svg)](https://github.com/jaffershashimi/agentic-feed/actions/workflows/publish.yml)
![Python 3.12](https://img.shields.io/badge/python-3.12-3776AB?logo=python&logoColor=white)
![No dependencies](https://img.shields.io/badge/dependencies-none-6EA8FE)
![Paper trading only](https://img.shields.io/badge/mode-paper%20trading%20only-F2C94C)

| | |
|---|---|
| **What is here** | The public market-data feed, its builder, and plain-language method notes. |
| **What is not** | Strategy code, rules, limits, account data and results. Those stay private. |
| **Stack** | Python 3.12 standard library, GitHub Actions, public and licensed market data. |
| **Humans** | The owner decides every rule and limit. Claude assists with review. No AI can place a real order. |

## How it works

![Public data to frozen rules to paper accounts to run records, then automated checks, Claude review and the owner](docs/diagrams/flow.svg)

Market data lands in hash-chained records: each row carries the hash of the one before it, so an edit is detectable. A rules engine sends orders only to broker **paper** accounts, each with its own written limits and its own ledger. Every job writes a run log, and a watchdog opens a GitHub Issue for anything missing or failed. A daily review reads the log and reports to the owner.

## The research funnel

![Idea, frozen spec, backtest, paper test, review, owner approval, live; a strategy can be retired at any step](docs/diagrams/strategy-lifecycle.svg)

- **Spec first.** An idea gets a frozen, hashed spec before any test.
- **Fixed windows.** Development, judge and final data are used in that order and never re-opened.
- **Written verdict.** Every outcome is recorded, including failures. Three rejected families in a row stop new families until the owner approves.
- **No pooling.** Paper, replay, synthetic and backtest results are never combined.

## A day

![A trading day: checks before the open, engines in the morning, monitoring, then close, reconcile and review](docs/diagrams/timeline.svg)

Jobs run on a weekday schedule around the US market session. Each job checks the New York clock and market calendar in its own code, so daylight-time changes and early closes do not move it. A gate can block new entries (exits are never blocked), and every entry carries a broker-side stop.

## Guardrails

- Per-trade loss is capped, each strategy has a halt line, and each account has an open-risk cap and an account halt.
- No short options legs are held into expiration week.
- A frozen limit changes only by the owner's written decision. The values are private.
- No AI places, previews, cancels or approves a real order.

## Go-live gates

All five must pass on paper before real trading is even discussed, and then only the owner decides: four clean weeks, 100 or more closed trades, positive result after fees, profit factor of 1.2 or better, and drawdown within limits. None is treated as met.

## Status

Paper only, none approved for real money. No strategy has shown a lasting edge. Account results, trade counts and per-strategy verdicts are not published here, so nothing on this page can be read as a performance claim.

## The feed

| File | What it is |
|---|---|
| [`feed/desk-feed.json`](feed/desk-feed.json) | Compact machine-readable feed (schema `agentic-feed/1`, at most 6,000 bytes) |
| [`feed/desk-feed.md`](feed/desk-feed.md) | The same content for people |
| [`feed/health.json`](feed/health.json) | Per-source status, `as_of` dates and errors |

Raw URLs: [desk-feed.json](https://raw.githubusercontent.com/jaffershashimi/agentic-feed/main/feed/desk-feed.json), [health.json](https://raw.githubusercontent.com/jaffershashimi/agentic-feed/main/feed/health.json). Values carry their source and date. Missing data is `null` and listed in `data_health`, never guessed. The feed's `regime` and `macro` labels are simple heuristics, not validated signals.

## Explore

| Want | Go to |
|---|---|
| Method notes and decisions | [docs/](docs/README.md) |
| The feed's fields | [docs/FEED_SCHEMA.md](docs/FEED_SCHEMA.md) |
| How a consumer must read the feed | [docs/DESK_CONSUMER.md](docs/DESK_CONSUMER.md) |
| Where the data comes from | [docs/DATA_SOURCES.md](docs/DATA_SOURCES.md) |
| How the system works today | [system/OPERATING_STATE.md](system/OPERATING_STATE.md) |
| Security and privacy | [SECURITY.md](SECURITY.md) |

| Path | What it holds |
|---|---|
| [`feed/`](feed/) | The published feed files |
| [`feed_pipeline/`](feed_pipeline/) | Feed builder, market calendar, option math, risk simulation, paper lab |
| [`scripts/`](scripts/) | Privacy check |
| [`tests/`](tests/) | Unit tests (standard library only) |
| [`third_party/`](third_party/) | A vendored MIT skill pack, unedited, at a pinned commit |

## Verify it yourself

Python 3.12 or newer, standard library only.

```bash
git clone https://github.com/jaffershashimi/agentic-feed.git && cd agentic-feed
python3 -m unittest discover -s tests -t .
python3 scripts/privacy_check.py
python3 -m feed_pipeline.build --out /tmp/feed && cat /tmp/feed/health.json
```

## Honest limits

- Small samples prove nothing, and paper fills are kinder than a real market.
- Outside commentary the system archives (public posts, news) is context only and never evidence.
- Nothing here is investment advice, and nothing here claims a profit.
- No license file has been chosen yet, so no reuse rights are granted beyond reading and running the code.
