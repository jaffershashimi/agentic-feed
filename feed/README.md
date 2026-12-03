# The published feed

These files are written by the `publish-feed` workflow. Do not edit them by hand.

| File | What it is |
|---|---|
| `desk-feed.json` | Compact machine-readable feed (schema `agentic-feed/1`, at most 6,000 bytes) |
| `desk-feed.md` | The same content for people |
| `health.json` | Per-source status, `as_of` dates and errors |
| `paper-lab.json`, `risk-sim.json`, `vol-core.json`, `research.json`, `release-context.json` | Model and context outputs: scenario experiments with stated assumptions, never account data |

Fields are described in [docs/FEED_SCHEMA.md](../docs/FEED_SCHEMA.md). A consumer should read [docs/DESK_CONSUMER.md](../docs/DESK_CONSUMER.md) first: check the schema, `data_health.core_ok`, the size and the session before using a value. Missing data is `null`, never guessed.
