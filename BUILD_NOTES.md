# Token Radar — build notes

## Entry
- Bounty: token-radar-01 — Build the best token launch radar, $1,325 USDC
  (1st $1,000, 2nd–5th $50, 6th–10th $25). Deadline Mon 2026-12-14 11:00 WAT.
- Account: @kaizenai-mentor (GitHub kaizenai-mentor). Wallet linked already;
  API key valid to 2026-12-27.
- Repo name (for the push step): `token-launch-radar` under kaizenai-mentor.
- Built: Sat 2026-11-28 ~22:54–23:05 WAT by a build subagent session.

## Kit and rules (read in full before building)
- Kit: https://make.fun/c/token-radar-01/kit, unpacked at
  `kit/token-radar-01-kit/` (bundle sha256 ea1c9dcc… per kit.json).
- RULES.txt + competition.yaml read in full. No agent restriction.
- program/v1: main.ts (Node 22, stdlib only) reads the sealed snapshot at
  /input/snapshot.json, writes board.json (100–4,000 rows), dashboard data,
  copies dashboard/ + screenshots/, writes dossier.json via
  vendor/makefun-board.ts. Runs twice, both runs byte-identical.
- Gate (7 rows): dashboard_files, board_file, sorted_by_value, coverage
  (watchlist 40/40), farm_steps (3–12 strings of 20–600 chars), screenshots
  (3–4, ≤512 KiB, long side ≤1440, short side ≥800), dossier_matches.
- Judge: AI judge, pairwise, criteria in order — (1) working radar covering
  the watchlist with stated implied values, screenshots and code agreeing;
  (2) value model from the snapshot's figures (TVL, 7d growth, time with no
  token), pre-token separated from live-token; (3) concrete farm plans with
  cost and time; (4) sortable/filterable dashboard with detail view;
  (5) looks made. The kit's starter is house anchor 2-plain (strength 0.593),
  so this entry is built to beat it, not to copy it.

## Snapshot (sealed, read-only)
- Source: DefiLlama https://api.llama.fi/protocols, fetched
  2026-11-14T01:18:33Z; `as_of` 2026-11-14; floor $50,000,000.
- 758 protocols at or above $5M TVL; 40 on the watchlist; 342 record no
  token (mcap, gecko_id and symbol all null); 158 record a token.

## Model radar-2 (lib/model.ts, written fresh)
- Rankable = records no token AND category not in {Bridge, Canonical Bridge,
  Liquid Staking, Liquid Restaking, Restaked BTC, CEX} AND name carries no
  version marker. That is the watchlist's own exclusion, applied to the whole
  snapshot. Board = all 40 watchlist rows + all 143 rankable below the floor
  = 183 rows. (20 above-floor pre-token protocols are left out: they are
  sub-products of a parent protocol in DefiLlama's record — e.g. Sentora
  Curator, Polymarket International — which is why the house's watchlist
  leaves them out too.)
- implied = round(TVL x 0.25 x growthMult x maturityMult x chainMult):
  growth = clamp(change_7d, -60, 120); growthMult = 1 + growth/100 x weight,
  weight 0.5 up / 0.75 down; maturity = 0.6 + min(age, 1095)/1095 x 0.4
  (age unknown: 365 days); chainMult = 1 + min(chains, 5) x 0.02.
- Top 5 by implied value: Steakhouse Financial $594.7M, Gauntlet $356.2M,
  Veda $335.0M, USDD $225.5M, Upshift $122.8M. Total implied $3.19B,
  median $3.7M. All 183 implied values distinct and non-increasing.
- Farm plans: 7 steps each (fresh wallet; category action; weekly action;
  hold 30–60 days by age; claim only from the protocol's own link; a
  category-specific risk step; a farm log), each with cost and time, derived
  from the protocol's own record. 7 steps x 183 rows, all within 20–600
  characters. The page regenerates the same steps from the same derivation:
  verified 0 mismatches against board.json.
- Live view: top 24 live-token protocols by market cap, set aside.

## Dashboard (dashboard/, written fresh; 39,213 bytes total, under the 64 KB dossier text cap)
- Dark navy + amber theme. Header (snapshot date, source, model version),
  stats strip (watchlist 40/40, 183 rows, 143 early, total $3.19B, median
  $3.7M, 24 live), fastest-growers strip, search, category + chain filters,
  watchlist-only toggle, Pre-token / Live token / Model sandbox tabs.
- Sortable columns (rank/implied, name, TVL, 7d, age). Detail dialog per
  protocol: model breakdown (TVL, growth, age, chains, all three multipliers,
  implied value, with the page recomputing the row and checking it against
  board.json), the 7-step farm plan, and a "records no token, not proof it
  has none" note.
- Model sandbox: sliders for base multiple, growth weight and maturity floor
  recompute the top 25 live from the same function, showing each protocol's
  move from the submitted board.
- No http/https addresses anywhere in the dashboard files (verified by grep).

## Verification
- `main.ts` run twice into fresh dirs: byte-identical output (diff -r clean).
- Board validated by script: 183 rows, ranks exactly 1–183, implied values
  non-increasing, all distinct, watchlist 40/40 covered, farm steps 7 per
  row within 20–600 chars, all slugs in the snapshot.
- Screenshots: 3 real Chromium renders (Playwright, cached Chromium build)
  at 1440x900 JPEG: 1-board.jpg (118,068 B), 2-detail.jpg (120,801 B),
  3-filtered.jpg (110,636 B). All viewed: board, Steakhouse Financial detail
  dialog, Lending filter (14 rows). No JS errors.
- Live-play smoke test (headless Chromium): sort by TVL ($2.75B first),
  Live tab (24 rows), sandbox slider 0.25 → 0.5 doubles rank-1 implied
  ($594.7M → $1.19B), search "gauntlet" (1 row), chain filter Solana
  (30 rows), watchlist-only + Solana (7 rows), detail dialog opens. No JS
  errors.
- Dossier: 506,672 bytes (cap 1.5 MiB), text 39,475 bytes (cap 65,536).
  board.json 289,967 bytes (cap 8 MiB). data.js 64,740 bytes.
- Two bugs found and fixed while building: (1) parseSnapshot dropped the
  mcap_usd field, so isPreToken matched nothing and the board held only the
  40 watchlist rows — fixed, board is 183 rows; (2) an extra closing paren
  in dashboard/app.js broke the whole page (SyntaxError) — fixed, node
  --check clean. A third issue: hash-only navigation did not re-render the
  page, so the detail/filtered screenshots were duplicates of the board —
  fixed with a hashchange listener, and the shots were retaken with a fresh
  page per view.
- vendor/makefun-board.ts copied unchanged, sha256 9ca51b6e… verified
  against kit.json. LICENSE is the kit's MIT license.
- Not submitted. No repo created, nothing pushed. Local commit only.

## Honest limitations
- The model is the entry's own claim: implied values are estimates from one
  snapshot, not prices, and the dashboard says so on every detail view.
- The snapshot is frozen at 2026-11-14; a protocol may have launched a token
  since. The board says "records no token", never "has no token".
- Chain reach is a small multiplier (max 1.10) and is the model's most
  debatable input; the sandbox lets the reader test it.
- "Shift DeFi +4448.47%" in the movers strip is the snapshot's own 7d
  figure for a tiny protocol, shown raw; the model clamps growth at +120%.
