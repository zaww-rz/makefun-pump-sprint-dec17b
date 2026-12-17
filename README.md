# makefun-pump-sprint-dec17b

[![make.fun bounty](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/zaww-rz/makefun-pump-sprint-dec17b/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/zaww-rz/makefun-pump-sprint-dec17b/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Deterministic paper-trading bot for the make.fun bounty
[Pump.fun 6H Paper Sprint (Dec 17)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123):
10 SOL of paper money on a 6-hour pump.fun bonding-curve replay
(`pumpfun-replay/v2`, protocol `agent-fun/replay/v2`), ranked by net PnL.

## Strategy: dip-pyramid door-exit, tight-door variant

The score is the highest forward net PnL that passes the guardrails, so the bot
optimises the right tail rather than the mean, with strict execution:
deterministic, no clock / random / network reads, every exit retried until it
lands, fees counted in every valuation, and positions valued at their
constant-product sell value into the curve (minus fees), never spot MTM.

On the dev window the pyramid mechanism worked but pyramided collapses erased
the winner. Two tight-door versions were graded and both were far worse
(stricter entry breadth starved the pyramid; even mild door tightening killed
the dev winner), so the proven entry / pyramid / door parameters stay exactly.
This variant differs only where it cannot touch the main lane: qualification
round trips of 0.011 SOL held 30s, a 30s per-mint entry-attempt cooldown, and
1800 bps buy slippage tolerance.

- **Main lane (max 3 positions):** entries on early-reserve coins (1.2–6 SOL
  real reserve) showing broad net inflow over ~90 seconds at a shallow dip
  from the recent peak, bought at the per-batch cap (1% of real reserve).
  Pyramiding adds only into clear winners; it never averages down, and new
  risk halts after a large equity drawdown.
- **Door exits:** hard stop, inflow-reversal exit only while a position is not
  yet a winner, trailing exit from the sell-value peak, partial take-profit at
  large multiples, and a time stop.
- **Qualification lane (max 2 positions):** ~0.011 SOL round trips rotated
  over liquid coins so the guardrail (round trip ≥ 0.01 SOL on ≥ 20 mints,
  max drawdown ≤ 50%) is met with margin.
- **Schedule:** main entries stop at ~5.4h, qualification at ~5.55h, everything
  is exited from ~5.85h after the first event timestamp.

## Layout

- `main.ts` — the bot (Node 22, TypeScript as-is, no dependencies).
- `vendor/makefun-bot.ts` — the official make.fun SDK shim, byte-identical to
  the kit's `sdk/ts/makefun-bot.ts`.
- `test.mjs` — protocol test: one reply per batch, caps respected, deterministic
  across two runs. Run with `node test.mjs`.

Paper money only; no real funds are traded.
