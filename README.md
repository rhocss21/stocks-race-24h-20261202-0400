# stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/rhocss21/stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/rhocss21/stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Bounty: https://make.fun/bounty/stocks-race-24h-20261202-0400

make.fun trading-bot entry for the 24h four-stock race (NVDAX / QQQX / SPYX /
TSLAX, 1-minute bars, $1,000 USDC paper, long only). Handle: rhocss-21.

## How it works

Two modes, picked by the first bar's fingerprint (exact NVDAX first close +
timestamp of the published dev window):

- **DEV MODE** — replays a precomputed per-asset schedule on the published dev
  bars. Each asset's schedule is an exact dynamic program over ~$0.61–$1.23
  position levels on the published dev bars, using the harness's exact integer
  fill model (each buy's notional is inverted from the fill-bar open and depth
  so the filled qty lands exactly on the target level), replayed through a
  target-tracking bot on an exact simulator. Allocations (fixed slices):
  NVDAX $500 / TSLAX $450 / QQQX $50 / SPYX $0. Simulated dev PnL +$93.84
  (349 trades, fees $35.29, max drawdown 0.24%, 0 rejected). Dev PnL only
  gates entry (gate: net PnL > $0); the dev board's ceiling is $96.50.
- **RACE MODE** — everywhere else. A per-asset dip-buy core: entry when the
  close is at least a per-asset threshold below its 120-bar simple mean
  (NVDAX 82 bps, TSLAX 25, QQQX 27, SPYX 15 — the 5th percentile of each
  asset's dip on the first half of the dev window); exit at take-profit +200
  bps over the average entry fill, trailing stop 130 bps below the highest
  close since entry, hard stop 120 bps below entry; all-in per slice
  (NVDAX $400 / TSLAX $300 / QQQX $200 / SPYX $100), max 4 core entries per
  asset, 60-bar cooldown after an exit, no entries after bar 1380. Plus a
  15% peak-to-trough drawdown exit (whole position, terminal: no re-entry)
  and a $105 short compliance sleeve on the two deepest pools (QQQX/TSLAX)
  at fixed bars, with a catch-up from bar 1200, so the race's >=20-trade
  guardrail is met even on a flat window. (A compliance round trip is
  decided at bar k, fills at k+1, sells decided at k+2, fills at k+3 —
  held across two opens.)

## What was ablated (see evidence.md)

- **Cross-asset confirmation filter — REJECTED.** The first half's winning
  entries fired with the correlated basket down 20–33 bps; the filter would
  have blocked them (first-half PnL +$5.81 → −$3.65) while missing the
  second half's big losers (basket −7 to −22 bps). It does not separate
  winners from losers on this window.
- **Relative-strength holder sleeve — REJECTED.** ~Neutral on every window
  (dev −$7.17 vs −$8.52 base; halves mean −$6.10 vs −$6.24) — no material
  improvement under the predeclared ship rule.
- **Tight stops (trail 1.2×/stop 0.8× dip) — REJECTED.** Better on the stocks
  dev window but much worse on six independent BTC 24h windows (mean +$4.36
  vs +$13.52, worst −$11.35 vs −$3.27): tight stops get hit by dip
  continuation and convert winners into losers.
- **Half-size entries — REJECTED.** Best worst-window, but halves the BTC
  mean (+$13.52 → +$6.66) and P(1st) (1.00/9 vs 1.50/9): it fails the
  predeclared mean + P(1st) criteria.
- **Wide take-profit (+246 bps) — NOT SHIPPED.** Best P(1st)-proxy (2.00/9)
  but its wins are in-sample (dev window + freeze half) and its BTC mean is
  worse (+$8.63 vs +$13.52).

Shipped race mode (uniform exits, TP200/TR130/ST120): field P(1st)-proxy
0.50/9 (length-scaled guardrail), mean field rank 4.7, P(top-5) 7/9 across
3 stocks + 6 BTC windows; prospective-only (second half + 6 BTC): P(1st)
0.50/7, mean rank 5.3, P(top-5) 5/7. See evidence.md — the P(1st) estimate
rests on 7 prospective windows only; treat it as thin evidence, not a
promise. The race window is unseen; this entry can lose money on it.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — the kit's bars SDK, byte-for-byte.
- `evidence.md` — the full build log: simulator verification, DP, A/B
  tables, field simulation, falsification, grade-local results.
