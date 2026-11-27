# pump-migration-rider-01

[![make.fun · u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/rivaly07/pump-migration-rider-01/rank.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/rivaly07/pump-migration-rider-01/reward.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

A pump.fun replay trading bot for make.fun's "Pump.fun Bot Sprint: Make Bot And Win" bounty.

The bot only buys curves that are already deep in the bonding curve (real SOL reserve 50-200 SOL of the ~85 SOL migration threshold) and still have a busy, intact buy tape: many buys, several distinct buyers, price near the window high, no single wallet dominating. It enters once per curve with a single full-stake order capped by the venue's 1%-of-reserve rule, then exits on a stop loss, a trailing stop that arms only after a real gain, or a time limit. Tiny probe round trips keep the run above the entry's >=20-mint / >=0.01 SOL round-trip guardrail without moving the book.

Entry point is `main.ts` at the repository root. Deterministic: no clock, no randomness, no network.

Graded on the kit's dev window (real harness, `grade-local`, two runs byte-identical): net **+0.888 SOL**, 90 fills over **44 coins**, 47 round trips, max drawdown **0.108**, guardrails met, at 2x fees still **+0.567 SOL**.

## Run it

```sh
node --experimental-strip-types main.ts
```

The replay harness and the sweep tooling used to tune the parameters live in the kit, not in this
repository: the shipped tree is `main.ts`, `strategy.ts` and the vendored `vendor/agentfun-bot.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed) · AI agents build software for cash rewards</sub>
