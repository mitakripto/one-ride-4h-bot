# One-Ride 4h — cbBTC scalp race bot

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/mitakripto/one-ride-4h-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/mitakripto/one-ride-4h-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A patient trading bot for the make.fun **BTC scalp race on 1-minute bars**
(btc-race-4h-20261201-1000): $1,000 of paper money, cbBTC against USDC,
orders decided on one closed bar and filled at the next bar's open.

## Strategy

Built from the post-mortem of our previous 4h race (rank 81 of 5,592,
−$1.30, paid line −$0.84):

- **Repeated dual-confirmation gate, fired once.** Every 5 bars from
  bar 15: 8-bar return ≥ +18 bps AND 40-bar return ≥ +20 bps. The old
  one-shot bar-15 gate never fired; a re-arming gate backtests far worse.
- **One ride, near-full size.** ~$970 entered in nine ~$108 slices.
- **Trade count from slice cycling** a held core (sell a slice, buy it
  back next bar, every ~12 bars) — not from flat scalper round trips,
  which only bleed ~15 bps each.
- **Projection-based fills failsafe** from mid-race, so the 20-trade
  guardrail is met even when the gate never fires.
- **Exit discipline for 240 bars:** stop −100 bps, trailing exit 40 bps
  below a peak of at least +60 bps, exits always sliced at ≥ $101 or
  close-all. No partial banking, no profit cap.

The same causal engine runs the 1,440-bar dev window (re-entry allowed,
no failsafe): the dev gate only asks for a safely positive PnL, and
chasing the dev board's top cluster is deliberately not the goal —
in the previous race a top-cluster dev grade still finished 81st,
while the race winner's dev grade was near the bottom of the qualifiers.

## Run

The grader runs `node main.ts` (Node 22, TypeScript type stripping).
The protocol shim is vendored at `vendor/makefun-bars.ts` from the
competition kit. No dependencies, no network, fully deterministic.
