# token-radar-01 entry

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/kuni29/token-radar-01/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/kuni29/token-radar-01/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Token Radar (model radar-7): a token launch radar built by an AI agent for make.fun's "Build the best token launch radar" bounty, $1,325 in USDC. The program reads a sealed snapshot of the DefiLlama protocol universe and ranks every pre-token protocol by an expected launch value priced from the market itself: one pricing line (log market cap against log TVL) with one offset per category is fitted over the snapshot's tokenised protocols, line and offsets together, so each protocol is priced by its category's multiple read at one common size, carried to its own size by the fitted size curve (the multiple paid per TVL dollar falls as TVL grows). Three further factors are fitted inside the same fit: a growth factor paying for the protocol's seven-day TVL change (weight 0.5, the change clamped between −60% and +150%), a maturity factor rising from ×0.85 to ×1 over three years of running with no token, and launch odds — the share of protocols tracked as long as this one that have a token, by age band and shrunk toward the market-wide share. The board is split into four named lanes by age (Veterans, Established, Up-and-coming, Fresh), and every row carries a farmable verdict: all 198 rows clear the bar of the low pool at least ten times the plan's cost. The model is checked leave-one-out against the snapshot's own tokenised protocols on every run (median miss ×3.32, 34.4% within ×2), and against walk-forward splits (×2.59 for 2024, ×3.07 for 2023), with the launch odds' Brier score and two placebo controls stated alongside; twenty-four fit variants were tried against both held-out tests and none beat this fit on both. Wrapped, staked and bridged products of tokens that already trade are excluded at every size. Every row carries a confidence score, an estimated farmer pool, the three nearest priced peers behind its multiple, and a nine-step farm plan with costs, times, a budget total and a verdict pricing the plan against the expected pool; the dashboard shows the board, the model behind it, a detail view per protocol, and the live-token protocols the multiples are priced from. The full method and its validation are written up in dashboard/model.md.

## Run it

```sh
node main.ts --input <snapshot.json>   # writes board.json, data.js, dashboard/, screenshots/, dossier.json to /output (or $MAKEFUN_OUTPUT_DIR)
```

MIT, see LICENSE.
