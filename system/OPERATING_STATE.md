# Agentic Lab operating state (public, no personal data)

Updated 2026-12-03. This page says in general terms how the system works today. Results, account figures, rule texts, limits, schedules and strategy details are kept in a private repository and are not published. This public repository holds the market-data feed, this explanation and some legacy pinned tools.

## Roles

| Who | Role |
|---|---|
| Owner | Decides every rule, limit and policy and places every real order. Live automated trading is paused. |
| Claude | Orchestrator and reviewer. Edits code in the private repository, reviews the day's runs, drafts specs for the owner. No Claude session places, previews, cancels or approves a real order. |
| GitHub Actions | Runs every automated job, on broker paper accounts only. |

## Current mode

- Paper trading only, on separate paper accounts that each have their own written limits, records and keys. Results are never pooled across accounts or with replay or synthetic data.
- Every strategy idea gets a frozen spec before any test, fixed data windows (development, judge, final) and a written verdict. Three rejected families in a row stop new families until the owner approves.
- Public data (news, macro values as first published, trading halts, official datasets) is archived in a hash-chained database. Archived commentary is context only and never evidence.
- A shadow review panel looks at candidate signals. Its verdict is recorded and never touches an order.
- Jobs run on a weekday schedule around the US market session. Each job checks the New York clock and market calendar in its own code, and a watchdog opens a GitHub Issue for any job that is missing or failed.

## Data sources

Broker market data and news come first, with a second read-only source used to cross-check, and FRED for macro context. Every number carries its source and date. The feed's own source matrix is [docs/DATA_SOURCES.md](../docs/DATA_SOURCES.md).

## Legacy pinned tools (raw URLs at a fixed commit, sha256 verified before use)

Since 2026-11-22 the engine and strategy code live in a private repository; this repository's main branch keeps only the market-data feed. The fixed commits below still serve these exact files by raw URL. They belong to the old paper desk, retired 2026-11-30, and nothing new is pinned here.

| Tool | Commit | sha256 |
|---|---|---|
| consumer/paper_ledger.py | 59b1eeb | bbed2756813ece1b0eddd60ee44d2659c1eee2681c91e9b8eb52251de02e976d |
| consumer/score_check.py | 59b1eeb | 1ca793e864893e94b5a249b14a2cb8156976e7c61cc3d194d75084dbd81e3b56 |
| consumer/compare_arms.py | 3e90c0a | de033bf8ea4067f645103fc6c179961ece94f8d6bad82806a79d35f8efe0f54f |
| consumer/replay_r2.py (engine, R2/R3/R4, with `--resolve` and `--entry-tolerance-pct`) | 16f9030 | b08553691022e810aa83c25d704bcff549293c50a4734f55f2435bf01f7aa544 (fallbacks: 5754d6b, da03d966..., without the tolerance flag; then 3efe54c, e86000b4..., without `--resolve`) |
| consumer/records_store.py (`checkpoint`: history guard for the ledger) | 5a3cadf | e1343b2b6cd0c1dd6db52bf821ab94259314bd02c833c9cc14391504e46d83b4 |
| consumer/rank_audit.py (stock-only rank and influence audit; analysis only) | e3e7c21 | 35149871fd14b8f3b905866f21f643f1977de81d4187fd2a4c521a815d77e612 |
| consumer/bar_archive.py (SIP 5-minute bar archive, testing mode; run by the daily review, not a schedule prompt pin) | f7c8838 | 1e721325cbdbea550c23b6636aa7a17ee0455f6aab39c9653a895966fed65d0a |
| consumer/alpaca_paper.py (Alpaca PAPER order tool; paper host only, dry run unless --submit; not in any schedule prompt; first plumbing test Nov 16) | 49de2f5 | c6719218ccff8acfb0a14f47df330f958c08963b0d93826428e97f990dac5e1c |
| consumer/replay_daily.py (REPLAY-DAILY, TEST ONLY, no schedule yet) | see note | pin set when the owner approves the first run |

Docs: [DESK_CONSUMER](../docs/DESK_CONSUMER.md). The tool docs are kept with the private code.

## Judging results

- PAPER, REPLAY, REPLAY-DAILY and SYNTHETIC are never pooled.
- Small samples prove nothing. Unknown fees mean unknown net.
- A rule proposal needs a paired holdout result past its evidence minimum and the owner's approval.

## Go-live gate (all required, then the owner decides)

4 clean weeks, 100+ closed paper trades, positive net after fees, profit factor 1.2 or more, drawdown within limits. None is treated as met.

## Adding data

New APIs: follow [docs/ADDING_A_SOURCE.md](../docs/ADDING_A_SOURCE.md) (public feed or private desk). The feed's own source matrix is [docs/DATA_SOURCES.md](../docs/DATA_SOURCES.md).
