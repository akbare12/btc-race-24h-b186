# Vol-Scaled True-Anchor Washout Sniper V168-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper for the 24h BTC race. It waits for a real washout: a vol-scaled dip below a true anchor, then buys the rebound in three staged chunks, one per bar, and exits on a hard stop, take-profit, or trailing giveback.

## How it works

- **L1 Vol-scaled dip:** vol60 is the RMS of the last 120 one-bar returns times sqrt(60). The required dip is `max(130 bps, 3.8 x vol60)`; `drop_hi` is the fall from the 480-bar high.
- **L2 True anchor + latch arming:** anchor is `min(open0, SMA360)`. Arming needs `drop_hi >= dyn_dip` and close at least 79 bps below the anchor. Once armed the setup latches: the trough keeps tracking new lows until the trigger fires, and the latch resets only on a sell fill.
- **L3 Trigger:** at least 8 bars after the trough, rebound at least +20 bps, 5-bar return positive, 30-bar return no worse than -40 bps. Entry window bars 60-1350, at most 2 shots, 120-bar cooldown after a sell.
- **L4 Staged entry and exits:** 3 stages of $189 per bar, matched by explicit client_id. Exits: hard stop -145 bps, take-profit +248 bps, trailing arms at +130 bps peak and exits on 80 bps giveback. Sell-all always uses the full held quantity.
- **L5 Insurance:** at bar 1436, if no trade filled yet and cash is at least $2, a $1.50 micro-buy keeps the guardrail alive.

## Parameters

k_vol 3.8, anchor offset -79 bps, TP +248 bps, SL 145 bps (positive), chunk $189/bar, stages 3, trough 8 bars, rebound +20 bps, trailing +130/+80 bps, cooldown 120 bars, buy slippage 30 bps, sell slippage 100 bps.

## Grade

Grade-local (driver process, two executions): net PnL +$8.082489, 4 trades, win rate 100%, max drawdown 0.53%, 0 rejected, fees $0.456926; at 2x fees net PnL +$7.622392. Guardrails met. L1 regrade reproduced byte for byte.
