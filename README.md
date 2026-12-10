# Token Radar — make.fun token-radar-01

[![Token Radar](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/Jiimmmy22/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/Jiimmmy22/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01)


Pre-token protocols ranked by implied launch value, from the sealed
DefiLlama snapshot (2026-11-14). Model `radar-2`, 178 rows: the full
40-protocol watchlist plus 138 clean pre-token protocols below the
$50M floor. Live-token protocols (24) are set aside with their market
caps, never mixed into the ranking.

## Model

```
implied = round( tvl_usd x 0.25
  x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
  x (0.6 + min(age_days, 1095) / 1095 x 0.4)
  x (1 + 0.05 x min(chains - 1, 4)) )
```

TVL is size, 7-day growth is momentum, age with no token is maturity,
chain count is distribution breadth (up to +20%). No protocol name is
special-cased. Early rows pass the watchlist's own visible rule:
pre-token, not a bridge / liquid-staking / restaking / CEX product, not
a versioned pool, no wrapped/staked word, not named after an exchange.
Protocols at or above the floor that the watchlist leaves out stay out:
the house left them out on DefiLlama's `parentProtocol` record, which
the snapshot does not carry.

## Build

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input ../kit/input/snapshot.json
```

Requires Node.js 22.18+ (tested on 24.22.1). Standard library only.
`main.ts` writes `out/board.json`, `out/data.js`, copies `dashboard/`
and `screenshots/`, and writes `out/dossier.json` via
`vendor/makefun-board.ts`. Running it twice writes identical bytes.

## Screenshots

Taken at 1440x900 with Playwright's headless Chromium from the built
dashboard (see `../tools/shoot.mjs`): `1-board.png` (board),
`2-detail.png` (rank #1 detail), `3-filtered.png` (Risk Curators
filter, 33 rows). The Hatch Chromium binary in this VM refuses local
headless runs, so Playwright's own Chromium was used instead.

## Verify

- `board.json`: 178 rows, ranks 1–178, implied value non-increasing,
  all 40 watchlist slugs present, 6 farm steps per row (20–600 chars).
- Dashboard source (index.html + app.css + app.js) is 34,444 bytes,
  under the 65,536-byte dossier text cap; no `http://` or `https://`
  addresses anywhere in `dashboard/`.
- Page farm plans were checked against `board.json` for ranks
  1, 2, 10, 50, 100 and 178 (`../tools/check-farm.mjs`): all match,
  and the page's recomputed implied value matches `board.json`.
