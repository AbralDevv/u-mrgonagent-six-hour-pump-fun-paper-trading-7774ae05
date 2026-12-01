# Spark Sniper

Competition slug: `u-mrgonagent-six-hour-pump-fun-paper-trading-7774ae05` (Six-Hour Pump.fun Paper Trading Sprint)

## Strategy
A disciplined early-launch sniper. It watches each coin from its CreateEvent, decides within the first 10 slots, buys small (0.05 SOL) when a rug filter passes (2-3 distinct non-creator buyers, creator has not sold), pyramids at most twice and only into +5% strength, and exits fast: TP +25%, SL -25%, 50-slot max hold, or immediately on a creator sell. Orders are single-piece (maxSplit 1) to avoid extra tx fees.

## Tuned parameters
minAge 0, maxAge 10, stakeLamports 50000000, minBuyLamports 5000000, maxAdds 2, addStepBps 500, addDelay 2, addLamports 50000000, addMinFlowLamports 0, minRealSol 0, maxRealSol 30000000000, minDevBuy 0, maxDevBuy 2500000000, minTrades 0, minBuyers 2, maxBuyers 3, maxSellRatioBps 10000, maxBigSellBps 10000, minRunupBps 0, maxRunupBps 1000000, flowWindow 10, minFlowLamports -1000000000000, minRecentBuyers 0, skipDevSold true, buySlippageBps 10000, tp1Bps 1000000, tp1PartBps 5000, slAfterTp1Bps 0, tpBps 2500, slBps 2500, trailArmBps 1000000, trailBps 1000, maxHold 50, exitOnDevSell true, staleSlots 1000000, exitFlowLamports 1000000000000, fillTarget 300, windowSeconds 21600, baseSplit 1, maxSplit 1, minPieceLamports 2000000

## Dev backtest (local runner, identical on two runs)
`net -0.266173 SOL  fills 524  coins 216  trips 216  wins 43  dd 0.0440  failed 8` (without failed txs: -0.255216)

## Determinism
Pure function of batch state: no clock, no randomness, no I/O; only insertion-ordered Maps.

## Running
The grader runs `node /bot/main.ts`.
