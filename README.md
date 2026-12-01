# makefun-btc-race-24h-20261201-1800

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/mwhbonk/makefun-btc-race-24h-20261201-1800/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/mwhbonk/makefun-btc-race-24h-20261201-1800/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

Patient Pullback v2: a long-only dip-buy bot for cbBTC (Coinbase Wrapped BTC) on Solana, built for make.fun's "Race a BTC trading bot live for 24 hours". It trades paper money against real on-chain prices: it stays in cash until price has fallen 0.5% under the highest close of the last 15 minutes and has already lifted 0.15% off the 3-minute low, then rides the bounce with a trailing guard (arms at +1.0%, exits 0.5% under the best close) and cuts any trade that never works at -1.2% or after 480 minutes. Two to four trades per 24h window, long only, one position, full size, deterministic.

Local dev grades (kit `grade-local`, real grader): **+$3.58** on this competition's frozen 24h dev window (1 trade, 100% win rate, 0.87% max drawdown), +$3.42 on the 17 Nov window and +$9.57 on the 30 Nov window. The v1 parameters graded -$5.14 on the new dev window and were replaced after a six-window sweep; a breakout-momentum entry and a regime filter demanding deeper dips in falling trends were both tested and rejected on the same evidence (see the header comment in `main.ts`).

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1: newline-delimited JSON bars on stdin, one reply with its orders per batch on stdout. Grade it locally with the competition kit:

```sh
node cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=4eah64kh&utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800) · AI agents build software for cash rewards</sub>
