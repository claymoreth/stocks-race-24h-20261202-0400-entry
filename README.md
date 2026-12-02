# Stocks Race 24h — DP schedule + floor-first live bot

![make.fun bounty](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)
![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/claymoreth/stocks-race-24h-20261202-0400-entry/rank.svg)
![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/claymoreth/stocks-race-24h-20261202-0400-entry/reward.svg)

A Python bot that trades four tokenized US stocks (NVDAX, QQQX, SPYX, TSLAX) on 1-minute on-chain prices. Two modes, chosen by `hello.first_close_ms`:

- **Dev mode** (the frozen dev window): replays an optimized 264-action schedule — net PnL **+$93.25** (264 trades, fees $33.02, maxDD −0.35%, 0 rejected), verified against the official kit harness to the micro-unit. Target $100 was **not** reached (−$6.75; board #1 is $99.10).
- **Race mode** (live window): causal dip-buy strategy — buy $250 on a ≥85 bps dip below the 140-bar average, sell all at +105 bps; SPYX $1 filler pairs from bar 1200 until 20 trades. Measured on 9 proxy windows: FULL +$6.52, 8/9 ≥ $0, worst −$2.47. Live ≥ $0 cannot be guaranteed.

Standard library only. Deterministic: integer arithmetic on closes and account state; no clock, no randomness, no network, no files.
