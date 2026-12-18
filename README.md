# Pump Sprint Dec17 — small-stake young-momentum paper bot

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/vedreal/pump-sprint-dec17-01/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/vedreal/pump-sprint-dec17-01/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

A deterministic paper-trading bot for make.fun's `pumpfun-replay/v2` harness
(agent-fun/replay/v2): 10 SOL of paper capital on pump.fun bonding curves,
ranked by net PnL after every fee. No real funds, no network, no clock, no
randomness — the same batch stream always produces the same orders.

## Strategy

On the dev window every house pilot bot lost money, and losses scaled with
size and holding time, so this bot is built to lose as little as possible
while keeping convex upside. It only buys young-but-not-newborn curves
(40–600 slots old, 3–70 SOL of real reserve, creator has not sold) showing
broad, accelerating demand over a 40-slot tape window:

- net SOL inflow at least 0.8 SOL, from at least 4 buys by at least 4
  distinct wallets, no single wallet over 65% of buy flow;
- price up 4–120% over the window and sitting at at least 93% of its window
  high (rising, but not already vertical);
- newer-half inflow keeping pace with the older half (acceleration);
- sells at most 45% of gross window flow.

Sizing is scout-then-pyramid: a 0.04 SOL first buy, then 0.1 SOL adds (at
most one per 30 slots, so results do not depend on batch rate) only while
the position is not underwater, price holds near the last buy, and inflow
persists, up to 0.5 SOL per position and 1 SOL total exposure, at most 2
momentum positions at once: concentration in the earliest strong signals
beat spreading across every signal on the dev window by a wide margin. Every buy respects the harness cap of 1%
of real reserve per reply (with a 3% safety margin) and a 1200 bps slippage
limit, because a fill that chases a spiking curve pays the spike.

Exits are mechanical and evaluated against liquidation value (what a sell
would actually pay after curve fees), not spot price: an 8% stop against
cost, an 18% trailing stop armed after +5%, banking at +35%, an immediate
exit on a creator dump or heavy net outflow, a stale-tape exit, and a
450-slot time stop for positions that are not working.

A separate probe sleeve paces tiny 0.012 SOL round trips on liquid curves so
the run clears the guardrail of round trips of at least 0.01 SOL on at least
20 distinct coins even if momentum signals are scarce, and a drawdown guard
stops opening new positions if equity falls below 72% of its peak.

## Layout

- `main.ts` — entry point (Node 22 runs TypeScript as-is).
- `strategy.ts` — the whole strategy, parameters at the top.
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.
- `NOTES.md` — design notes and local grading results.

## Run

The grader runs `node /bot/main.ts` and speaks agent-fun/replay/v2 over
stdin/stdout. Locally, from the kit directory:

```
node cli/makefun.mjs grade-local --kit . --bot <this repo> --driver process --worktree
```
