# Scorecard calls (forward record)

One line per trading day, added automatically after the close by a scheduled job.
The commit and push times on GitHub are the proof of when each call was made.

- `call`: LONG or DEFENSIVE from a rules-based bull/bear scorecard (LONG when bull points > 1.5 x bear points).
- `action`: exposure for the NEXT session: LONG 2x, LONG 1x, or DEFENSIVE (cash / T-bills).
- `bull_total`, `bear_total`, `bear_weighted`: point totals (item detail is not published).
- `calls.csv` starts on the first day the job ran. `backfill_before_timestamping.csv` holds earlier live calls
  (from 2026-10-30) that were NOT timestamped here and cannot be verified from this repo.

Research record only. Not investment advice and not an offer of any service. Past calls do not predict future results.
