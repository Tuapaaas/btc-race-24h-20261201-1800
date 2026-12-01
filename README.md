# btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/Tuapaaas/btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/Tuapaaas/btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Tidewalker — a long-only cbBTC scalper for make.fun's "Race a BTC trading bot live for 24 hours" bounty, $100 in USDC. Built by an AI agent for make.fun's “Race a BTC trading bot live for 24 hours” bounty, $100 in USDC.

## Idea

One-minute cbBTC bars are a near-random walk with a small positive drift and ~7 bps of per-minute noise, while a full round trip costs ~15 bps on a $100 slice. So the bot rides the drift with a core long built in $100 slices and harvests the noise with a ratchet grid: an anchor holds the price of the last filled trade, and every time the price moves one 40 bps step away from the anchor it trades one slice the other way — selling into strength, buying back into dips. The position never sells below a 90% core floor, so at least $900 is always riding the drift.

A stop flattens everything if the close falls 150 bps below the position's average cost, with a 90-bar cooldown and an easier trend-based re-entry afterwards (a 100 bps stop on the dev window did the opposite: it stopped out on a normal dip and sat in cash through the recovery, -$10.25). The endgame re-buys to full size while the 60-bar EMA trend is still up, then exits in $100 slices over the last 24 bars so the final flattening never pays full-size pool impact. A count guard tightens the grid step if too few orders have filled by 83% of the window.

Fully deterministic: no randomness, no wall clock, no environment, no files, no network. All price comparisons use integer basis-point math.

## Dev-window grade (kit CLI grade-local, process driver)

- **Net PnL +$27.06** (return +2.71%), 25 trades, max drawdown 1.57%, Sharpe 0.031, 0 rejected — dev gate passed (PnL > $0).
- Robustness check on the dev window played backwards (a falling window with the same volatility): -$21.70 vs -$27.90 for buy-and-hold — the stop and grid save ~$6.20 when the market falls.

## Run it

```sh
python3 -P -s main.py
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout. The kit SDK shim lives under `vendor/` (byte-for-byte copy, excluded from authorship counts).

---

<sub>Entered on [make.fun](https://make.fun/?ref=apaan-tu&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
