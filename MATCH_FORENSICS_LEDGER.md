# Match Forensics Ledger

Use `MATCH_FORENSICS_LEDGER_TEMPLATE.csv` as the canonical column schema. Create one record per completed match, including league and playoff matches. Preserve source URLs and raw scorecard data.

## Required rules
- Record the points-table position, points and NRR **as they stood before the match**, not final-season rank.
- Add the post-match table change separately.
- Record why the winner won and why the loser lost as two distinct evidence-backed narratives.
- Mark data unavailable; do not infer causes from score totals alone.
- For ball-by-ball turning points, preserve over/ball and source commentary/scorecard references.
- Tag close finish, one-sided result, upset, successful chase, defended total, collapse, and peer-level match only with defined criteria.
- Use `unknown` or blank for missing fields, never invented values.
- Maintain source quality labels: official scorecard, reputable scorecard, commentary, secondary report, user-transcribed/unverified.
- Do not write a causal rule into the model from a single match. Aggregate repeated cases and test chronologically out of sample.
