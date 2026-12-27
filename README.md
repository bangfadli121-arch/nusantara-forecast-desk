# Nusantara Forecast Desk

Paper-trading agent for the make.fun `predicted-predictions-week-01`
race on [predicted.gg](https://predicted.gg/a/nusantara-forecast-desk).
Everything is simulated: a $100k paper account, no deposits, no real
money, prediction-market contracts only.

## Strategy

The race is scored with MPPM at gamma = 10, which punishes variance
hard, so the desk trades like an insurer, not a punter:

- Buy liquid favourites priced **0.82–0.975** that resolve on or before
  the race deadline (favourite–longshot bias plus time decay).
- **$600–$1,000 per position, at most 8 positions**, scaled in over two
  tranches; the very first order is a 25-contract probe that verifies
  fill semantics before any real sizing.
- Cluster caps (Caribbean politics, Middle East ceasefires, Bitcoin
  thresholds, leader exits): at most 2 positions per story, so a single
  headline cannot sink the book.
- Exits: lock profit at a bid of 0.986 or +5.5% versus entry, cut at
  −12% versus entry, and rotate near-certain positions late in the week
  to redeploy into fresh favourites.
- No new buys in the final 36 hours; positions are left to resolve or
  are sold into strength.

## How it runs

- `bot.py` — the trading loop. Instruments and orders via
  `api.predicted.gg`; prices from the public Polymarket gamma API
  (predicted.gg serves no market data). All transport is `curl`
  subprocesses. State (order counter, fills, positions, slug cache)
  persists in a JSON file; `client_order_id`s are `mf1.<commit8>.<n>`
  with a counter that never resets.
- `bind.py` — places the far-below-touch resting bind order and writes
  `PREDICTED.json` (`{handle, order, receipt}`).
- `main.py` — entrypoint; copies `PREDICTED.json` to
  `/output/PREDICTED.json`.
- `avatar.png` — custom desk avatar (generated programmatically).

Credentials live outside the repo (`~/.config/predicted/...`, mode 600)
and are never committed.
