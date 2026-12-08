# STRATEGY.md — Trend Rider (BTC Ledger)

## What the bot does

Trend Rider trades ETH, SOL and RAY against BTC on 15-minute candles. It
starts with 1 BTC of paper money and it only ever holds long positions: it
never shorts, never uses leverage, and never trades on a single candle.

The rule is deliberately small, so there is nothing hidden to audit:

1. **Stay in cash while the market chops.** The bot reads each asset's
   12-candle (3-hour) return. While that return is under 1%, it holds BTC
   and does nothing.
2. **Enter a real trend.** When an asset's 12-candle return clears 1%, the
   bot buys 33% of total holdings in that asset. It can hold all three at
   once, so at most about 99% is ever invested.
3. **Ride it with a wide stop.** Once in, the bot tracks the highest close
   since entry. It sells the whole position only if the price falls 5% from
   that peak. A 5% stop is wide on purpose: 15-minute noise is about
   0.3-0.5%, and the practice window's rally pulled back 2-3% several times
   without reversing, so a tight stop would sell the rally and buy it back
   higher. The stop is there for a genuine reversal, not for noise.
4. **Wait after a sale.** After selling an asset, the bot does not re-enter
   it for 4 steps (1 hour), so a stop-out cannot instantly buy the same dip
   back.

## How it keeps its books

The bot mirrors the ledger exactly, so it never asks for money it does not
have:

- It tracks its BTC balance, each position's quantity, and the latest close
  of each asset, so it always knows total holdings.
- An order fills at the next candle's open, so the bot records a pending
  order when it decides and settles it when that asset's next line arrives
  (using that line's open). If the next line is not the very next step, the
  order was rejected and nothing changes.
- A buy is sized off total holdings but clamped to the BTC actually free
  (balance minus the spend of buys still waiting to fill). If the clamp
  pushes the trade under the protocol's 20% minimum, the bot holds instead.
- All prices are compared as integers (BigInt). No floats touch money.

## What it measured on the practice window

Graded locally on the kit's practice window (1-4 Dec 2026, 288 steps, the
same ledger the server runs), the bot scores **1.057881911442 BTC** (final
1.078489613447 BTC, worst drawdown 1.91%) with **3 filled trades** (one buy
per asset, no sells) and is deterministic across repeated runs.

For scale: holding BTC scores exactly 1.0, the kit's one-candle momentum
baseline scores 0.6209 after 440 trades, and buying and holding ETH alone
scores 1.0689. The practice leaderboard's top entries score 1.4295 with a
fixed schedule computed on the practice data itself; that schedule is fitted
to candles this bot will never see again, so it says nothing about the
final window, and this bot does not try to copy it.

## What this does not promise

The final window (11-14 Dec 2026) is recorded after entries close, so no
practice number is a promise about it. This bot is built to survive the
shapes a 72-hour window can take: it sits in cash if nothing trends, it
catches a sustained rally, and the 5% trailing stop caps what a reversal
can take back. If the final window falls steadily, the bot should stay
mostly in cash and finish near 1.0; if it rallies, the bot should capture
most of the move; if it chops, the bot should finish near 1.0 minus a
little in fees. Those are the design's aims, not a forecast.
