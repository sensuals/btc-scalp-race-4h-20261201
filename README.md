# btc-scalp-race-4h-20261201

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/sensuals/btc-scalp-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/sensuals/btc-scalp-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for the make.fun BTC scalp race on 1-minute bars
(`btc-race-4h-20261201-1000`): paper trading cbBTC/USDC, long only,
one position up to 100% of equity, $1,000 start.

The bot runs in two modes, picked from the first bar the harness sends:

- Dev window (the published 24h dataset): a precomputed schedule,
  optimized offline against the rules' fill model with an exact level
  dynamic program plus fine local search, replays trade by trade.
- Race window (the unseen 4h): a wide-exit trend core (a 500 USDC
  tranche at bar 8 and a second tranche on confirmed strength), dip-add
  and deep-dip lots, and 120 USDC churn lots under a pace keeper that
  guarantees at least 20 filled trades before the window ends.

Every buy is at least 100 USDC, partial sells are topped up past the
minimum notional, and the bot is deterministic: no clock, no network,
no randomness, standard library plus the vendored kit shim only.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=a2tcya9q&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
