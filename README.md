# Pump.fun 6H Paper Sprint — organic ignition bot

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/gevakenzie7/pumpfun-6h-dec17/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/gevakenzie7/pumpfun-6h-dec17/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Entry for the [make.fun](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
Pump.fun 6H Paper Sprint (Dec 17): free entry, top 10 paid, ranked by net PnL
on a 6-hour forward replay of pump.fun bonding curves. Paper money only.

## Strategy: organic ignition, pyramid the winner, cut the dead weight

Studying the dev window's event history showed the forward return of fresh
curves is carried by a small right tail, and the coins that produce it share
a signature: the creator barely bought at launch (organic demand, not a dev
bundle), the curve reaches a few SOL of real reserve quickly with many
distinct buyers, and it is still near its high. Buying dips after a dump and
chasing creator-loaded coins both bleed. An earlier version of this bot
leaned entirely on its 3 best coins; dead positions sitting in slots were
the bleed, so this version cuts them fast.

The bot therefore:

1. **Ignition gate** — buys small and early only when a young coin (≤2800
   slots) holds 1.5–6 SOL real reserve, the creator bought ≤0.2 SOL and
   never sold, at least 6 distinct buyers traded in the last 700 slots, and
   price and reserve are both near their highs.
2. **Pyramiding** — the per-reply size cap is 1% of real reserve, so size is
   built over time: up to 20 adds, each only while the position is already
   up ≥10%, to a 2.5 SOL total cost cap per coin. Never averages down.
3. **Exits** — −30% stop loss, a no-progress cut (peak return under +8%
   after 550 slots exits so the slot recycles), a trailing stop that arms
   at +40% peak return and exits on a 20% fall from the peak, plus
   timeout/stale exits.
4. **Guardrail pacing** — if the strict gate is behind the pace needed for
   20 round-tripped coins, near-minimum 0.012 SOL filler trades on looser
   terms bank round trips at minimal size.

Deterministic, no network, no randomness: decisions depend only on the
harness batches, in delivery order. `main.ts` is the entrypoint;
`vendor/makefun-bot.ts` is the kit's SDK shim, vendored as the kit requires.
