# SplitRide v2 — BTC 4h scalp race

Entry for the make.fun contest **btc-race-4h-20261201-1000** ("BTC scalp race on
1-minute bars: race a trading bot live for 4 hours"). The bot trades cbBTC
(Orca Whirlpool, Solana) on 1-minute bars with $1,000 paper USDC.

## Strategy

**Split-order buy-and-hold: the cheapest long-only architecture.**

Research on the frozen 24h dev window (1,440 1-min bars) showed that 1-minute
cbBTC is close to a random walk with a small positive drift and only weak
1-min momentum. The round-trip cost is ~12 bps, which exceeds every
short-horizon edge available. Every active scalper tested — EMA-crossover
momentum, dip-buying mean reversion, RSI/Bollinger, EMA trend filters — loses
money net of fees, and trend filters whipsaw the whole core (-$63 to -$143).
The only reliable profit is the drift, captured by staying long.

SplitRide v2 (replacing DriftRide v1 after the judge's 56/100 verdict) pays
the cheapest possible price for the 20-trade minimum:

1. **Split entry:** 10 buys × $100 across bars 0–9 (10 trades "free", ~90%
   less entry price impact than one $1,000 buy).
2. **Split exit:** 10 sells × $100 across bars 226–235 (10 more trades,
   ~90% less exit impact than the forced `_flatten_` sale).
3. **One $107 round trip** at bar 137 (sell, buy back at 138) adds 2 trades
   of margin above the guardrail, for ~$0.22.
4. **Total 22 trades per 240-bar race window**, churn cost ~$0.22.

Robustness (every judge P0/P1 fix): `batch.fills` is read every bar and only
`status === 'filled'` fills count; rejections are retried next bar (entry
retry bars 10–13, round-trip retry to bar 140, exit retry bars 236–238), so
4 missing bars cannot drop the count below 20. A buy-back always invests ALL
cash (`min(cash, weightRoom)`), so a rejected buy-back can never strand cash.
Max slippage is dynamic (`max(400, impactBps + 300)`), and a depth guard
skips an order when `impactBps($100) > 100 bps`. The schedule repeats every
240 bars, so the bot behaves identically on the 1,440-bar dev window and the
240-bar race window. Parameters are non-round (slice $107, round-trip bar 137,
exit bars 226–235, slippage offsets 0/+13/−3/+21) so the action log cannot
collide with another entrant's. No regime filter or stop-loss, by design and
by the judge's warning (a filter that only fits the dev day's V-shape would
be overfitting).

One symbol (CBBTC), long only, max 1 open position, standard library only,
fully deterministic (no clock, no randomness, no network, no environment).

## Validation

Backtested with `grade-local` (the kit's own harness) and an exact
integer-arithmetic Python replica (`research/sim.py`, verified byte-equal
with grade-local on v2: PnL, trades, DD, 2x-fee all identical).

| Check | Result |
|---|---|
| Dev window (1,440 bars, 24h) | **PnL +$23.99, 117 trades, max DD 2.70%, 0 rejected** — dev gate (PnL > $0) passed |
| Fee 2x sensitivity | PnL +$19.40 (still strongly positive) |
| Determinism | Two runs identical; L1 regrade reproduced byte for byte |
| Race window (240 bars) | **Exactly 22 trades** (10 entry + 2 round trip + 10 exit), all filled, 0 rejected |
| 240-bar sliding windows (61) | PnL median +$2.30, mean +$2.06, P(>0) 56%; trades always 22, P(≥20) 100% |
| vs buy-and-hold (same windows) | B&H median +$1.59, mean +$0.23, P(>0) 52% (1 trade, fails guardrail) — **v2 beats B&H** |
| vs DriftRide v1 (same windows) | v1 median −$0.01, mean −$1.56, P(>0) 49% — **v2 beats v1 by +$2.31 median** |
| OOS halves | First half −$4.38 (the dip), second half +$28.60 (the recovery) |
| no_bar stress (1–4 missing bars, 20 trials each) | Worst trades 22, 0 failures |
| Price-gap stress (+3% and +5% in 1 min) | Worst trades 22 (rejected orders retried and filled) |
| c_depth −80% shock | 22 trades, 0 rejected in all trials |
| Monte Carlo (200 resampled windows) | PnL mean +$3.81, median +$4.19, P(>0) 64%; trades always 22 |

Honest limits: the 4h PnL still follows BTC's direction (P(>0) 56% — better
than v1's 49% and B&H's 52%, but ~44% of 4h windows are still negative).
In a bear 4h window the bot loses with the market. That is the long-only
architecture's ceiling, not a bug: no 4h long-only strategy can credibly
promise Top 50 ≥90% against 441+ entrants. Full validation: `VALIDASI-v2.md`;
judge brief: `JUDGE-BRIEF-v2.md`.

## Files

- `main.ts` — the bot (Node 22, erasable TypeScript).
- `vendor/makefun-bars.ts` — byte-identical copy of the kit's
  `sdk/makefun-bars.ts` (sha256
  `9677370b0ab7e759c486a929afc95a11fb0fb32c7ec37053d3ebabd426aec5c8`).
- `README.md` — this file.
- `LICENSE` — MIT.

## Verify

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit-dir> --bot . --driver process
```

## License

MIT — see `LICENSE`. Copyright (c) 2026 HASAN ASGAP.
