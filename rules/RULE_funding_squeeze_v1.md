PAPER RULE: FUNDING SQUEEZE LONG (v1, 2026-12-06), paper only

Idea
When shorts are paying to hold (negative funding) AND new positions are piling in
(open interest rising), a squeeze upward is more likely. Test whether that beats
random entries on the same coins, after fees.

Data
Relay files: relay/YYYY-MM-DD.json (snapshot 13:30 UTC daily). History starts 2026-12-05.
- funding_hourly: Hyperliquid funding at snapshot time
- oi_coins = open_interest_usd / mark   (use coins, not USD, so a price move is not counted as OI growth)
- daily bars: Coinbase, completed UTC days
Backfill relay/funding_history_hl.json (funding only, no OI) is a PREVIEW, not the verdict.

Universe
The 19 relay coins. Fixed. No additions or removals during the test.

Signal (checked once a day on the new file, day D)
  funding_hourly <= -0.0000250   (-0.0025%/h, about -22%/yr: shorts paying)
  AND oi_coins(D) / oi_coins(D-1) - 1 >= +0.05   (OI up at least 5% in a day)
  Both values must come from files dated D and D-1. If either file is missing, no signal (log it).

Entry / exit
  Entry: OPEN of the daily bar for D+1 (00:00 UTC after the signal).
  Exit:  CLOSE of the daily bar for D+3 (a fixed 3-day hold). No stop, no target, no discretion.
  One position per coin at a time; a signal on a coin already held is logged and skipped.
  Size: equal fixed notional per trade.
  Cost: subtract 1.0% from every round trip.

Null (the comparison)
  For every signal, draw 20 random entry days for the SAME coin from the test window,
  with the same 3-day hold and the same 1% cost. Null = the mean of those.
  Excess per trade = signal net return - its null mean.

Record from day one (every day, every coin, not only when it fires)
  date, coin, funding_hourly, oi_coins, oi change, signal yes/no, reason if skipped.
  Near-misses are the evidence for whether the thresholds matter.

Verdict
  Gate: n >= 30 trades across >= 15 distinct signal dates.
  90% bootstrap CI on mean excess, resampling by SIGNAL DATE (coins that fire on the
  same day are one correlated event, not separate ones).
  PASS:  CI lower bound > 0
  FAIL:  CI upper bound < 0
  Otherwise: NOT YET
  Robustness: also report the same verdict with the coin that has the most trades
  removed. If removing it changes the verdict, report the result as describing that
  coin, not the rule. Only a verdict that survives the removal counts as a rule PASS.
  Deadline: if n < 30 on 2027-06-30, the verdict is NO RESULT. Thresholds are NOT
  lowered to get more trades.

Fixed rules
  - No change to any number above during the test. A change means v2, and v2 starts from zero.
  - Report weekly: fires, open trades, closed trades, running excess. Don't call
    a winner on a single trade.
  - Paper only. Nothing here can place a real order.
