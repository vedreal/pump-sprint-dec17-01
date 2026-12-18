# Notes

## What the dev window taught

- Every house pilot bot lost money on the dev dataset (`src-calib`,
  128,058 events): momentum −9.43 SOL, reversion −4.36 SOL, sniper
  −0.47 SOL, equal-weight −0.02 SOL (and it fails the 20-coin guardrail).
  Losses scaled with position size, concurrency, and holding time: curve
  fees are ~1.25% each way, so churn is a tax with no offsetting edge.
- My first version (mature curves, 1.6 SOL stake, 4 concurrent positions,
  slow exits) lost −2.76 SOL in grade-local. The fixes that mattered, in
  order: much smaller stake, fast mechanical exits judged on liquidation
  value, young-curve entry window (40–600 slots), and at most 2 concurrent
  momentum positions. Concentration in the earliest strong signals beat
  spreading across every signal by a wide margin; 3+ concurrent positions
  fell off a cliff in sweeps.
- Pyramid adds are throttled to one per 30 slots and only on batches where
  the coin traded, so behaviour does not depend on batch rate.
- Guardrail probes (0.012 SOL round trips on liquid curves, paced toward
  24 distinct coins in the first 2.5 hours) cost about −0.015 SOL on dev
  when run alone, and guarantee the 20-coin round-trip guardrail even if
  no momentum signal fires in the final window.

## Local test results

Graded with the kit CLI (`grade-local --driver process --worktree`, two
executions, byte-identical action logs):

- Final parameters: net PnL **+0.0799 SOL**, 92 fills over 32 coins,
  35 round trips, win rate 17%, max drawdown 1.6%, guardrails met
  (32 coins with a ≥0.01 SOL round trip). At 2× fees it is −0.008 SOL,
  so the edge is thin and mostly three good coins; this is a
  lose-little, keep-convex-upside design, not a money printer.
- Parameter sweeps used a local simulator port from the kit; verified it
  reproduces grade-local exactly (net PnL and order-for-order) before
  trusting any sweep result. One early sweep series used expanded
  per-slot batches, disagreed with grade-local, and was discarded.

## Risks for the final window

The final is a fresh 6 hours, not the dev window. The main risks are
signal scarcity (mitigated by probes for the guardrail, not for PnL),
two dead positions occupying both momentum slots, and fee drag if the
window is choppier than dev. Exposure is capped at 1 SOL of the 10 SOL
bankroll, so a bad window should stay a small loss rather than a blow-up.
