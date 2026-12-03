# Method notes

Plain-language notes on how the feed is built and how its model outputs are meant to be read. Nothing here changes a trading rule, and nothing here contains account data. Rule texts, limits and results are kept privately.

| Group | Note | What it covers |
|---|---|---|
| Feed | [FEED_SCHEMA.md](FEED_SCHEMA.md) | Every field of the published files |
| Feed | [DESK_CONSUMER.md](DESK_CONSUMER.md) | How a consumer must read the feed (freshness, health, fallbacks) |
| Feed | [DATA_SOURCES.md](DATA_SOURCES.md) | Source matrix and publishing decisions |
| Feed | [ADDING_A_SOURCE.md](ADDING_A_SOURCE.md) | How a new source is added, and when it stays private |
| Feed | [FRED_V2.md](FRED_V2.md) | Bounded macro release context |
| Models | [OPTION_MATH.md](OPTION_MATH.md) | Option pricing helpers |
| Models | [RISK_SIM.md](RISK_SIM.md) | Risk simulation (assumptions, not measured edge) |
| Models | [PAPER_LAB.md](PAPER_LAB.md) | The early paper-lab scenario output |
| Models | [RESEARCH_RUNNER.md](RESEARCH_RUNNER.md) | The feed's research outputs |
| Decisions | [PAID_DATA_DECISION.md](PAID_DATA_DECISION.md) | When paid data is worth buying |
| Decisions | [DESK_PROPOSAL.md](DESK_PROPOSAL.md) | An archived proposal for how a desk consumes the feed |

Diagrams used on the front page are in [diagrams/](diagrams/): three Mermaid sources, each with a compact SVG copy.
