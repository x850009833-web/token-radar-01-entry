# token-radar-01-entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/x850009833-web/token-radar-01-entry/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/x850009833-web/token-radar-01-entry/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar (radar-2) — a program that reads a sealed DefiLlama protocol snapshot and writes a web dashboard ranking the pre-token protocols by what a launch would be worth, each with a farm plan. Entry for the make.fun token-radar-01 bounty.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>

## The model (radar-2)

A protocol is ranked only when it records no token and is not a wrapped, staked or bridged product of a token that already trades — the watchlist's own rule, applied to every row at any size. Implied value follows only from the snapshot's figures:

```
implied = round( tvl_usd x 0.25
               x (1 + clamp(change_7d, -60, 120) / 100 x 0.5)
               x (0.6 + min(age_days, 1095) / 1095 x 0.4)
               x (1 + 0.01 x (min(chains, 10) - 1)) )
```

Age is the days since DefiLlama first listed the protocol; an unlisted age uses 365 days. No protocol name is special-cased. The board holds all 198 rankable pre-token protocols: the 40 on the watchlist plus 158 below the floor. Live-token protocols are set aside with their market caps shown, never mixed into the ranking.

Each row carries a seven-step farm plan derived from its category, chains, TVL and age, with a cost and a time on every step.

## Layout

- `main.ts` — the entrypoint: reads the snapshot, writes the board, the data and the dossier
- `lib/model.ts` — the model, the farm plans and the snapshot parser
- `vendor/makefun-board.ts` — make.fun's dossier library, byte for byte as the kit ships it
- `dashboard/` — the static page (index.html, app.css, app.js); renders with no network
- `screenshots/` — the board, a protocol's detail view and a filtered view, taken in a headless browser from this dashboard

Snapshot: DefiLlama protocol index as of 2026-11-14 (758 protocols, 40 on the watchlist).
