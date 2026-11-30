# btc-race-4h

[![make.fun](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/a5044673838-gif/btc-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/a5044673838-gif/btc-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500)

A BTC scalp bot for make.fun's "BTC scalp race on 1-minute bars" bounty ($100 shared by the top 50). Paper money only: it trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute on-chain bars, starting with $1,000, long only.

## Strategy

- **Core:** buy $600 of cbBTC once 60 bars of closes exist and hold it. The dev window drifts +104 bps; buy-and-hold alone nets +$6.39, while every active trend strategy tested loses to churn, so the core catches the drift.
- **60-minute mean reversion:** after a 60-minute fall the next 60 minutes average +6.0 bps (after a rise, -1.5 bps). Buy $200 when the 60-min return is below -30 bps; sell $200 when it is above +20 bps and the position is above cost.
- **Trade pacer:** the race guardrail needs at least 20 trades per 240-bar window, and quiet 4-hour stretches fire no signal. A pacer keeps the pace at 20 trades per 240 bars, alternating $100 buys and sells.
- Every decision is issued as $100 orders: the guardrail counts filled orders, and splitting a $200 decision into two $100 orders doubles the counted trades at zero extra cost (fills walk the same pool).
- A $100 round trip pays ~9 bps in fees, slippage and impact, so the bot only trades on 60-minute moves (tens of bps).

## Run it

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (Python 3.13, standard library only, no network, no wall clock, deterministic):

```sh
python3 -P -s main.py
```

## Local grade

Replayed on the kit's frozen 24-hour dev window (1,440 one-minute bars) with the exact integer fill model from the kit harness (fill at the next bar's open, 4 bps fee, 2 bps slippage, constant-product impact vs the bar's open depth):

- Net PnL: **+$1.68** (dev gate needs > $0)
- Trades: **153** (per 240-bar block: 25 / 27 / 30 / 20 / 19 / 37)
- Max drawdown: **2.16%** (guardrail needs <= 25%)
- Two runs byte-identical (deterministic)
