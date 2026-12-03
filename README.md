<p align="center"><img src="docs/diagrams/banner.svg" alt="agentic-feed. Frozen rules, public tools, and a written record of every paper trade. Paper trading only. No real orders. Real trading stays off until the go-live gates pass." width="100%"></p>

The public window into Agentic Lab: a small research system that tests trading rules on three paper accounts, under limits written down before any trade, with every result kept on record. This repository publishes the market-data feed and this overview. The engine, the strategies, their rules, the archives and every result run from a private repository (since 2026-11-22). Results and assessments stay there; this page describes how the system is built and what it does not claim.

**Paper trading only. No real orders. Real trading stays off until the go-live gates pass.**

[![ci](https://github.com/jaffershashimi/agentic-feed/actions/workflows/ci.yml/badge.svg)](https://github.com/jaffershashimi/agentic-feed/actions/workflows/ci.yml)
[![publish-feed](https://github.com/jaffershashimi/agentic-feed/actions/workflows/publish.yml/badge.svg)](https://github.com/jaffershashimi/agentic-feed/actions/workflows/publish.yml)

## System at a glance

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":20,"rankSpacing":26,"padding":14,"htmlLabels":false}}}%%
flowchart LR
  A("Market data<br/>and archives"):::base --> B("Frozen<br/>rules"):::base --> C("Three paper<br/>accounts"):::key --> D("Checks and<br/>audit"):::base --> E("Owner<br/>decides"):::ink
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/glance.svg](docs/diagrams/glance.svg)</sub>

## What this is, and what it is not

| This is | This is not |
|---|---|
| A paper-trading research system with rules frozen before testing | A fund, a signal service or investment advice |
| Public, pinned tools anyone can re-run and match byte for byte | A claim that any strategy makes money (none has shown an edge yet) |
| A written record of every result, including the failures | A system where an AI can place a real order |

## Architecture

Market data from public and licensed sources lands in hash-chained archives (each row carries the hash of the one before it, so an edit is detectable). A rules engine sends orders only to Alpaca **paper** accounts: a stock account, an options account and a research account, each with its own written limits and its own ledger. A separate research lane reads the same archives, writes specs and a strategy registry, and runs a shadow debate panel on candidate signals; that lane sends no orders and its verdicts never touch an order. Every job writes a run log; a watchdog compares the day's expected jobs with that log and opens a GitHub Issue for anything missing or failed. A daily Claude audit reads the log and the Issues and reports to the owner.

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":34,"rankSpacing":40,"padding":14,"htmlLabels":false}}}%%
flowchart TB
  DS("Data sources"):::base --> AR("Hash-chained<br/>archives"):::base
  AR --> EN("Rules engine"):::key
  EN --> SP("Stock paper"):::base
  EN --> OP("Options paper"):::base
  EN --> RP("Research paper"):::base
  AR --> RS("Research and shadow<br/>debate, no orders"):::base
  RS --> RG("Strategy registry"):::base
  SP --> RL("Run log"):::base
  OP --> RL
  RP --> RL
  RL --> WD("Watchdog"):::base
  WD --> IS("GitHub Issues"):::base
  RL --> AU("Claude audit"):::base
  IS --> AU
  AU --> BD("Owner"):::ink
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/architecture.svg](docs/diagrams/architecture.svg)</sub>

## Daily timeline

Times in Pacific with Eastern beside them. The research account's entries run inside the options engine's window. Every job checks the New York clock and the market calendar in its own code, so daylight-time changes and early closes do not move it.

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":34,"rankSpacing":44,"padding":14,"htmlLabels":false}}}%%
flowchart TB
  S0("Daily screens<br/>4:17 PT<br/>7:17 ET"):::base --> T1("Pre-open check<br/>5:31 PT<br/>8:31 ET"):::base --> T2("Open check<br/>6:37 PT<br/>9:37 ET"):::base --> D1("Shadow debate packs<br/>6:43 PT<br/>9:43 ET"):::base --> T3("Stock engine<br/>7:02 PT<br/>10:02 ET"):::key --> T4("Options and research<br/>engines 7:47 PT<br/>10:47 ET"):::key --> T5("Risk monitor<br/>hourly from 8:47<br/>to 11:47 PT"):::base --> T6("Pre-close check<br/>12:45 PT<br/>15:45 ET"):::base --> T7("After-close<br/>1:35 PT<br/>16:35 ET"):::base --> T8("Reconcile<br/>2:47 PT<br/>17:47 ET"):::base --> T9("Daily review<br/>3:05 PT<br/>18:05 ET"):::base --> T10("Run audit<br/>3:23 PT<br/>18:23 ET"):::ink
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/timeline.svg](docs/diagrams/timeline.svg)</sub>

| Job | PT | ET |
|---|---|---|
| Daily screens (context shortlist, places no order) | 4:17 | 7:17 |
| Options pre-open check (a failure keeps the day dry) | 5:31 | 8:31 |
| Options open check (quotes live, spreads sane) | 6:37 | 9:37 |
| Shadow debate packs (evidence only, no order) | 6:43 | 9:43 |
| Stock engine start | 7:02 | 10:02 |
| Options engine, then the research account's entries (backups 8:07 and 8:27 PT) | 7:47 | 10:47 |
| Watchdog, morning | 8:01 | 11:01 |
| Risk monitor, hourly (report only unless a frozen exit or halt fires) | 8:47 to 11:47 | 11:47 to 14:47 |
| Pre-close check | 12:45 | 15:45 |
| Watchdog, afternoon | 1:17 | 16:17 |
| Stock after-close | 1:35 | 16:35 |
| Options reconcile | 2:47 | 17:47 |
| Claude daily review | 3:05 | 18:05 |
| Run audit | 3:23 | 18:23 |

The archives refresh four times a day on weekdays and once on Saturday. An hourly Claude fallback routine starts any job GitHub skipped, inside that job's own window.

## Risk guardrails

Layers from the smallest unit up. These are the layers the options program's frozen limits sit in. The exact limits and account sizes are written in the private engine code and stay private. A frozen limit changes only by the owner's written decision.

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":34,"rankSpacing":44,"padding":14,"htmlLabels":false}}}%%
flowchart TB
  L1("Per structure<br/>max loss capped"):::warn --> L2("Per strategy<br/>halt at limit"):::warn --> L3("Per account<br/>open risk capped"):::warn --> L4("Account halt<br/>at limit"):::warn --> L5("Expiration week<br/>no short legs"):::warn --> L6("Real orders<br/>never by AI"):::ink
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/guardrails.svg](docs/diagrams/guardrails.svg)</sub>

## Go-live gates

All five must pass on paper before real trading is even discussed. Then the owner decides, and only the owner can place a real order. No AI places, previews or approves a real order.

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":34,"rankSpacing":40,"padding":14,"htmlLabels":false}}}%%
flowchart TB
  G1("4 clean weeks"):::base --> G2("100+ closed trades"):::base --> G3("Positive after fees"):::base --> G4("Profit factor ≥ 1.2"):::base --> G5("Drawdown in limits"):::base --> G6("Owner decides"):::ink
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/golive.svg](docs/diagrams/golive.svg)</sub>

## Failure monitoring loop

GitHub's scheduled jobs on this account start late or are dropped, so time-critical runs are started directly and each job checks its own time window in code before acting.

```mermaid
%%{init: {"theme":"base","fontFamily":"Inter, Helvetica, Arial, sans-serif","themeVariables":{"fontFamily":"Inter, Helvetica, Arial, sans-serif","fontSize":"15px","primaryColor":"#F1F5F9","primaryTextColor":"#0F172A","primaryBorderColor":"#64748B","lineColor":"#64748B","edgeLabelBackground":"#F1F5F9","tertiaryColor":"#F1F5F9"},"htmlLabels":false,"flowchart":{"curve":"basis","nodeSpacing":34,"rankSpacing":40,"padding":14,"htmlLabels":false}}}%%
flowchart TB
  F1("Late cron"):::warn --> F2("Claude starts run"):::key --> F3("Clock check"):::base --> F4("Watchdog compares"):::base --> F5("GitHub Issue"):::base --> F6("Daily audit"):::base --> F7("Fix and lesson"):::ink
  F7 -.-> F1
  classDef base fill:#F1F5F9,stroke:#64748B,stroke-width:1.5px,color:#0F172A;
  classDef key fill:#2563EB,stroke:#2563EB,stroke-width:1.5px,color:#FFFFFF;
  classDef warn fill:#F1F5F9,stroke:#B45309,stroke-width:2.5px,color:#0F172A;
  classDef ink fill:#0F172A,stroke:#64748B,stroke-width:1.5px,color:#FFFFFF;
```

<sub>Static copy: [docs/diagrams/failure-loop.svg](docs/diagrams/failure-loop.svg)</sub>

## Current status

Paper only, three accounts, none approved for real money. 78 strategy ideas are on record in the private registry, each with a frozen spec before any test and a written verdict after it. **No strategy has shown a lasting edge, and none is approved.** Account results, trade counts and per-strategy verdicts are not published here; they are kept in the private repository so that nothing on this page can be read as a performance claim.

The go-live gates below are unchanged and none is treated as met.

## Repository map

| Path | What it holds |
|---|---|
| [`feed/`](feed/) | The public market-data feed (`desk-feed.json`, `health.json`) |
| [`feed_pipeline/`](feed_pipeline/) | Feed builder, market calendar, option math, risk simulation, paper lab |
| [`scripts/`](scripts/) | Privacy check |
| [`third_party/`](third_party/) | A vendored MIT skill pack, unedited, at a pinned commit |
| [`tests/`](tests/) | Unit tests (standard library only) |
| [`docs/`](docs/) | Method notes; [`docs/diagrams/`](docs/diagrams/) holds the diagrams on this page |
| [`system/`](system/) | Operating state and rule texts |

## How to verify this yourself

Python 3.12 or newer, standard library only.

```bash
git clone https://github.com/jaffershashimi/agentic-feed.git && cd agentic-feed
```

```bash
python3 -m unittest discover -s tests -t .
```

```bash
python3 scripts/privacy_check.py
```

```bash
python3 -m feed_pipeline.build --out /tmp/feed && cat /tmp/feed/health.json
```

## Honest limits

- Small samples prove nothing. Early paper counts say little either way.
- Paper fills are not real fills. Paper accounts can be kinder than a real market on price and size.
- Paper, replay, synthetic and backtest results are never pooled; each is reported on its own.
- Outside commentary the system archives (public posts, news) is context only and never evidence.
- The feed's `regime` and `macro` labels are simple heuristics, not validated signals.
- Nothing here is investment advice, and nothing here claims a profit.

## What this repository never contains

Account balances, positions, orders, fills, broker identifiers, personal records, keys or secrets. `scripts/privacy_check.py` enforces a pattern guard in CI and before every publish. Keys live only in GitHub Actions secrets. No license file has been chosen yet.

<details>
<summary>Feed details and raw URLs</summary>

- `feed/desk-feed.json`: compact machine-readable feed (schema `agentic-feed/1`, at most 6,000 bytes).
- `feed/desk-feed.md`: the same content for people.
- `feed/health.json`: per-source status, `as_of` dates and errors.

Raw URLs:

- https://raw.githubusercontent.com/jaffershashimi/agentic-feed/main/feed/desk-feed.json
- https://raw.githubusercontent.com/jaffershashimi/agentic-feed/main/feed/health.json

Values carry their source and date. Missing data is `null` and listed in `data_health`, never guessed. How Agentic Lab runs today: [system/OPERATING_STATE.md](system/OPERATING_STATE.md). Rule texts and results are kept privately.

</details>

<details>
<summary>All method docs</summary>

- `docs/FEED_SCHEMA.md`
- `docs/DESK_CONSUMER.md` (how a consumer must read the feed)
- `docs/DATA_SOURCES.md`
- `docs/ADDING_A_SOURCE.md`
- `docs/FRED_V2.md` (bounded FRED release context)
- `docs/OPTION_MATH.md`, `docs/RISK_SIM.md`, `docs/PAPER_LAB.md`, `docs/RESEARCH_RUNNER.md` (the feed's model and simulation outputs)
- `docs/DESK_PROPOSAL.md`, `docs/PAID_DATA_DECISION.md`

The engine and strategy docs moved to the private repository with the code on 2026-11-22.

</details>
