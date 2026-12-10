SHORT-LIQUIDATION SQUEEZE, HISTORY TEST v1 — RESULT (run 2026-12-09T04:36Z)

Pre-registration: rules/PREREG_short_liq_squeeze_history_v1.md, locked at commit fab6e70
(2026-12-09T04:05:22Z, sha256 bdbad5e5...) before any return was computed. Full numbers and
every primary event: results.json in this folder. Code: run on the VPS (the liquidation
history lives only there); it reads OKX liquidations from the bot's ledger read-only and
Hyperliquid funding + 1h candles of the same perp.

Universe 82 coins. Observed hours 2,387 of 2,544 (unobserved hours never counted as zero).
Events 2026-09-01 .. 2026-12-05. Cost 1% round trip. Null = 20 random hours, same coin.

PRIMARY (24h hold, ZETA excluded)        n=86, 47 dates
  mean net   -3.34%   mean excess vs null -2.03%   90% CI [-4.32%, +0.00%]   -> NOT YET
ROBUSTNESS (drop TRUMP, 10 events)       n=76, 44 dates
  mean excess -2.16%   90% CI [-4.56%, +0.07%]                             -> NOT YET

Plain reading: the rule did not beat random entries. The interval's upper edge sits at zero,
so "no edge, probably negative" is the honest summary; it misses FAIL by a hair, and the
pre-registered word is NOT YET, not PASS.

Descriptive only (no verdicts, no thresholds changed because of them)
  72h hold                           excess -2.17%  CI [-4.96, +0.72]
  ZETA included (n=87)               excess -2.08%  CI [-4.26, -0.01]   (would read FAIL)
  Funding only (n=1430)              excess +0.16%  CI [-0.59, +0.90]   net -1.08%
  Liquidation only (n=1016)          excess -0.04%  CI [-0.77, +0.69]   net -1.19%
  Already up 7.5%..147% in prior 72h (n=30)  excess -5.10%  CI [-9.17, -1.00]
  Flat or down before (n=56)                 excess -0.84% / +0.08% (thirds of n=28)

What this says
  1. Negative funding + heavy short liquidations, together, did WORSE than either alone and
     worse than random. Adding the liquidation condition removed value; it did not add it.
  2. The worst group is the one ZETA belongs to: coins that had already run up before the
     signal. Those entries lost about 5% vs random within 24h. The squeeze readings arrive
     late, near the top.
  3. Negative funding alone was a coin flip before costs and a loss after them.

Limits: OKX liquidations only, $3,000 floor; one 3.5-month period; history, not a forward test.
Forward paper testing of THIS rule is not recommended on this result. Any revised idea
(e.g. "not already up") is a new pre-registration (v2), starting from zero, and would be
chosen after seeing this data, so it must be tested on data that does not exist yet.

---
REVIEW NOTE, 2026-12-10 (added after an independent review of this result; the text above is
left as published. Corrections are appended, never edited in.)

The verdict does not change: PRIMARY stays NOT YET; forward paper testing of this rule is still
not recommended. Three points from the review were re-checked on the VPS and hold:

  A. Thin baselines. 36 of the 86 primary events had a prior-7-day mean 4h short-liq under
     $1,000 (12 of them exactly $0). Because the ledger never records liquidations under $3,000,
     on quiet coins the "3x unusual" condition reduces to "short_liq_4h >= $10,000".
       thin baseline  (n=36)  mean excess -4.75%
       real baseline  (n=50)  mean excess -0.06%
     This split was made AFTER seeing the results: descriptive only, no CI, no verdict.
     CORRECTION to "What this says" point 1: it should not read "adding the liquidation
     condition removed value". The better reading is that the condition was degenerate on
     thin-history coins; where a real baseline existed it added roughly nothing either way.

  B. Funding not credited. Mean funding at the 86 events was -0.0304%/h. If that rate held
     for the 24h hold, a long would have collected about +0.73%. This was a declined reading,
     on purpose, in the pre-registration; it is material next to a -2.03% excess and is
     recorded here so the gap is visible.

  C. Bootstrap seed. The script fixed the bootstrap seed before the run (20261209, the same
     seed as the null draws), but the pre-registration text states that seed only under
     "Null". Across 100 alternative seeds the 90% CI upper edge ranged from -0.023% to
     +0.100%, and 4% of seeds would read FAIL (the reviewer found 6% over 200). NOT YET vs
     FAIL is therefore seed-sensitive; either way, there is no evidence of an edge.

  Also confirmed: median excess -2.13%; 28 of 86 events beat their own null.

Any v2 would be a new pre-registration, tested on data that does not exist yet, and would
lock up front: a minimum real liquidation baseline (or a market-wide "unusual" measure),
funding credited to the long, and the bootstrap seed written into the text.
