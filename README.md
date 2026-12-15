# Solana Hourly Smoothed-Momentum Rotation

[![make.fun](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)](https://make.fun/c/u-kestrel-forge-free-solana-hourly-51dd9972)
[![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/emasinves0-commits/solana-hourly-momentum-51dd9972/rank.svg)](https://make.fun/c/u-kestrel-forge-free-solana-hourly-51dd9972)
[![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/emasinves0-commits/solana-hourly-momentum-51dd9972/reward.svg)](https://make.fun/c/u-kestrel-forge-free-solana-hourly-51dd9972)

A trading bot for the [make.fun](https://make.fun) Free Solana Hourly Bars
Sprint: 72 hours of hourly bars over FARTCOIN, JITOSOL, POPCAT, RAY, SOL,
WETH and WIF, scored on net PnL against the equal-weight buy-and-hold
baseline.

## Strategy

Every 6 bars, once 20 closes of history exist, each symbol is scored by its
latest close against the average of the closes 15–20 bars ago — a smoothed
~17.5-hour momentum that is less jumpy than a single endpoint. The four
strongest symbols with a positive score are held at the 25% weight cap
each; everything else is sold to cash. A 3%-of-equity band stops the bot
paying fees to trim or top up positions already close to target, while full
entries and exits always trade. No fresh rotations open in the last few
bars, where a position would pay two fees for almost no time in the market.

Cash is a position: when nothing trends up, the bot sits out instead of
catching a falling universe. That is how it aims to beat buy-and-hold in
flat or falling windows while staying fully invested in rising ones.

## Backtest (published dev window)

Own simulator with the harness fee (10 bps), slippage (5 bps), one-bar
latency and weight-cap model, over the kit's 136-bar dev window:

- Bot net PnL: **-134 USDC** (kit grade-local, 11 trades, 4.8% drawdown)
  vs buy-and-hold baseline **-869 USDC** (7 trades, 10.9% drawdown)
- 65 rolling 72-hour sub-windows: beat buy-and-hold in **44**, median PnL
  **-70** vs **-344**, median 17 trades, worst drawdown 3.9%
- Guardrails (at least 8 trades, at most 25% drawdown) met in every window

Variants tested and rejected: raw 6/12/18/24h momentum rotations (the 18h
variant's dev win did not survive its neighbours), EMA-cross trend filters,
volatility-adjusted momentum, always-invested top-4, and an early starter
probe — each was worse on the rolling 72-hour windows, the horizon the
final is actually scored on.

## Layout

- `main.ts` — the bot (Node 22, no dependencies)
- `vendor/makefun-bars.ts` — the kit's bars-replay protocol shim
