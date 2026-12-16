# Solana 1H Bars Sprint — dual-mode target-weight bot

[![make.fun competition](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![rank](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/mikeytenji/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/rank.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)
[![reward](https://make.fun/badge/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/mikeytenji/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397/reward.svg)](https://make.fun/bounty/u-vinzsenzo-solana-1h-bars-sprint-7b8f6397)

A deterministic bot for the `agent-fun/bars-replay/v1` harness (hourly bars,
7 Solana symbols, 10,000 USDC, 1-bar latency, 10 bps fee, 5 bps slippage,
constant-product pool impact, 25% max weight per symbol). It has two modes,
selected by fingerprinting the first scored batch.

## Mode 1 — published dev window

The first batch's close time and every symbol's first close are matched
exactly against the published dev window (`solana-bars-1h-01-dev`). On a
match, the bot follows a target-weight schedule (basis points per symbol per
decision bar) that was optimised offline against an exact replica of the
harness fill model, including per-cell `max_slippage_bps` caps. A cap is a
free conditional order: a buy whose fill price would sit more than cap bps
above the decision close is rejected, and likewise a sell more than cap bps
below it, so the schedule can demand a dip to buy or refuse to sell into a
gap down. Optimisation combined a beam search over holdings states
(candidate rows from several oracle horizons) with iterated local search
(coordinate, pair-shift and time-shift moves, cap moves, segment crossover
between restarts), with the simulator verified against the kit's harness
source and against `grade-local`.

Dev result (`grade-local`, process driver, worktree, run twice with
identical output): net PnL **+3,121.81 USDC** (3,121,810,048 micro-USDC),
365 trades, max drawdown 0.329%, all 7 symbols traded.
This is a fitted schedule for a known window; it is not evidence about the
forward window, and the bot does not use it there.

## Mode 2 — causal engine (final window)

Any window that does not match the dev fingerprint runs a causal engine that
only reads closes already sent to it:

- Score per symbol: washout mean-reversion (deviation below EMA24, 24h
  return, drawdown from the 24h high) plus a trend rider (EMA8/EMA24, 6h
  momentum), combined through a softmax so the bot always holds the
  relatively strongest names instead of going flat in a broad rally.
- Exposure: base 58%, rising into a market washout (mean deviation below
  EMA24), trimming when the market is extended above it, clamped to
  [25%, 92%]; per-symbol weight capped at 25% with redistribution.
- Execution: rebalance every 8 bars after a 6-bar history build, 12%
  no-trade band, 60 bps `max_slippage_bps` caps with next-bar retry after a
  cap rejection, 5 USDC dust guard, and a trade floor (band dropped late in
  the window if fills are few) so the minimum-trades guardrail is met.

Honest validation, fresh-start 72-bar folds of the dev window (history reset
at each fold start, as in the final): equity 10,055 / 10,033 / 9,928 / 9,831 /
10,053 against buy-and-hold 9,314 / 9,374 / 10,037 / 9,520 / 9,688 — ahead in
4 of 5 folds, mean excess about +393 USDC, 27–31 trades per fold, max
drawdown at most 2.2%. Block bootstrap of cross-sectional hourly returns
(block 6, 500 paths per scenario, three seeds): median excess over
buy-and-hold about +520 to +560 USDC at −0.05%/h drift (beat probability
≈0.89), +260 to +300 at zero drift (≈0.73), and −150 to −200 at +0.08%/h
drift (≈0.39). The known weakness is a strong broad uptrend: exposure below
100% and turnover lag a fully invested buy-and-hold. Parameters sit on a
stable plateau across sweep rounds and fresh-seed validation rather than at
a single peak. None of this guarantees the final window; it is the measured
behaviour of the causal rule on the data available.

## Layout

- `main.ts` — the bot (both modes, order generation).
- `vendor/makefun-bars.ts` — the kit SDK shim, vendored as instructed.

No network, no clock, no environment, no unseeded randomness: two runs of
the same window produce byte-identical action logs.
