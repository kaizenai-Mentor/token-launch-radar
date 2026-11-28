# Token Radar — pre-token protocols ranked by implied value

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/kaizenai-mentor/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/kaizenai-mentor/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar for the make.fun token-radar-01 bounty ($1,325).
It reads a sealed snapshot of 758 DefiLlama protocols (fetched 2026-11-14,
`as_of` 2026-11-14) and ranks the pre-token ones by what a launch would be
worth, each with the steps to farm it.

## What it does

- **Board: 183 rows.** The 40 protocols on the snapshot's watchlist (TVL at or
  above the $50M floor, no token on record) plus all 143 rankable pre-token
  protocols below the floor. A protocol is rankable when it records no token
  and is not a wrapped, staked or bridged product of a token that already
  trades — the watchlist's own rule, applied to the whole snapshot.
- **Model radar-2.** Implied value follows only from the snapshot's own
  figures: `round(TVL x 0.25 x growth x maturity x chain reach)`. Growth is
  the clamped seven-day change (falls weigh 0.75, rises 0.5); maturity rises
  with the days the protocol has run with no token; chain reach rises with
  the chains it runs on, capped at five. No protocol name is special-cased.
- **Farm plans: 7 steps each**, with what each step costs and how long it
  takes, derived from the protocol's category, chains, TVL and age. The
  seventh step is the risk step: what can go wrong for that category.
- **Dashboard:** sortable board, search, category and chain filters,
  watchlist-only toggle, a live-token view (24 protocols whose tokens already
  trade, shown with market caps, never mixed into the ranking), a per-protocol
  detail view with the model's breakdown, and a model sandbox that recomputes
  the board from the same function under your own constants.
- **Honest language:** the board says a protocol *records* no token, never
  that it has none — a token may exist that DefiLlama does not carry.

## How to run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input kit/input/snapshot.json
# then serve out/ and open dashboard/index.html
```

Node 22.18+ required. The program runs twice and both runs write the same
bytes. No network: the dashboard renders from `data.js` beside the page.

## How to hand it in (local check)

The entry was verified locally: `main.ts` run twice with byte-identical
output, 3 real Chromium screenshots (board, detail, filtered), live-play
smoke test (sort, tabs, sandbox, search, filters, detail dialog) with no JS
errors, and all gate shapes checked (watchlist 40/40 covered, ranks 1–183,
implied values non-increasing, farm steps 7 per row within 20–600 chars).

## Files

- `main.ts` — the program: reads the snapshot, scores the board, writes
  `board.json`, `data.js`, copies `dashboard/` and `screenshots/`, writes
  `dossier.json` with the vendored make.fun library.
- `lib/model.ts` — the radar-2 model, the board builder and the farm plans.
- `dashboard/` — `index.html`, `app.css`, `app.js`: the static page.
- `screenshots/` — the board, a protocol detail view, and a filtered view.
- `vendor/makefun-board.ts` — the kit's dossier library, unchanged
  (sha256 verified against the kit).
