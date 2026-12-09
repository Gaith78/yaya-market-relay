PRE-REGISTRATION: SHORT-LIQUIDATION SQUEEZE, HISTORY TEST (v1, 2026-12-09), research only

Locked by git commit BEFORE any return is computed. Any change to a number below = v2, from zero.
Requested by Yaya 2026-12-09 ("do the split"): history test runs on the VPS (the liquidation
history exists only there); this file and the results are published here so the cloud task
can audit both. Forward paper testing is a separate, later step.

Question
When shorts are paying funding AND shorts are being liquidated unusually hard, does buying
beat random entries on the same coin, after costs? And does the liquidation condition add
anything over negative funding alone?

What was seen before this file was written (disclosed, so it can be discounted)
- ZETA, 2026-12-06..12-09 hourly: price, Hyperliquid funding, OKX liquidations. It motivated
  the question, so ZETA is EXCLUDED from the verdict and reported separately.
- The liquidation ledger's coverage only: row counts, exchanges, gaps, size floor. No returns.

Data
- Liquidations: the VPS bot's ledger, OKX only, 2026-08-25 onward. side BUY = a short was
  liquidated. Rows below $3,000 were never recorded (collector floor). Not published raw.
- Funding: Hyperliquid fundingHistory (hourly, rate stamped on the hour).
- Price: Hyperliquid 1h candles of the SAME perp.
- Observed hour: a UTC hour with at least one ledger row of ANY coin. An unobserved hour is
  "not looked", never "zero liquidations" (154 of 2,546 hours were unobserved at lock time).

Universe (mechanical, fixed at run time by these rules, no hand edits)
- Coins with >= 50 ledger rows in the window AND a Hyperliquid main-dex perp of the
  IDENTICAL name with candles and funding covering the window. No name mapping (kPEPE etc.
  are left out rather than guessed).
- ZETA excluded from the verdict (see above).

Signal, evaluated at the close of hour h for coin c
  funding_hourly(c, h) <= -0.0000250            (same threshold as RULE_funding_squeeze_v1)
  AND short_liq_4h >= $10,000
  AND short_liq_4h >= 3 x mean 4h short-liq of c over the prior 7 days (observed hours only)
  AND short_liq_4h >= 2 x long_liq_4h
  where short_liq_4h / long_liq_4h = USD of BUY / SELL rows for c in hours h-3 .. h.
  All four hours h-3 .. h must be observed hours, else c is not evaluated at h.
  Debounce: after an event on c at h, no event on c before h+24.

Trade
  Entry: OPEN of hour h+1. Exit (PRIMARY): CLOSE of hour h+24. Secondary: CLOSE of h+72.
  Cost: 1.0% subtracted per round trip. Funding received by a long is NOT credited
  (declined reading: crediting it would flatter the signal).

Window
  Event hours from 2026-09-01T00 (7 days of prior liquidation history) to 2026-12-05T23
  (so every 72h exit exists). Data cutoff 2026-12-08T23:59Z.

Null
  For each event: 20 random hours on the SAME coin, drawn from hours in the window that are
  observed and have full forward data; same horizon, same cost. RNG seed 20261209.
  Excess per event = event net return - mean of its 20 null net returns.

Verdict (PRIMARY = 24h only; one test, alpha spent once)
  Gate: n >= 30 events across >= 15 distinct UTC event dates. Otherwise NO RESULT.
  90% bootstrap CI (10,000 resamples) of mean excess, resampling EVENT DATES (coins firing
  the same day are one correlated event).
  PASS: CI lower > 0.  FAIL: CI upper < 0.  Otherwise: NOT YET.
  Robustness: same verdict with the coin that has the most events removed. A PASS that does
  not survive the removal describes that coin, not the rule.

Descriptive only (no verdict, no threshold changes because of them)
  - 72h horizon.
  - ZETA included.
  - Funding-only arm: funding condition alone, same debounce, window, null, cost. Shows
    whether the liquidation condition adds anything (marginal lift, not correlation).
  - Liquidation-only arm: the three liquidation conditions alone.
  - "Early or late": events split by the coin's return over the 72h before entry (terciles).

Fixed rules
  - Paper/research only. Nothing here can place an order or change the bot.
  - Published results: per-event rows (coin, hour, returns, null mean, excess) and the
    verdict block. No raw ledger rows.
