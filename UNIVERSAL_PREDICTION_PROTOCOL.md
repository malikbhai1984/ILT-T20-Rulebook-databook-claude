# Universal T20 Match Prediction Protocol

**Status:** Mandatory operating standard for every AI assistant, analyst, script, and future chat using this repository.  
**Scope:** ILT20 first; adaptable to other T20 leagues only when the relevant league and venue data are available.  
**Core rule:** Predict from verified evidence and explicit uncertainty. Never guess, fabricate, or promise a perfect result.

## 1. Non-negotiable principles

1. Do not publish a winner pick until the minimum analysis in Section 2 has been attempted.
2. Use current, match-specific information. Check the match date, local start time, venue, competition, team names, match status, and whether the match is upcoming, live, or completed.
3. Separate verified facts, model estimates, assumptions, and unknowns. Cite or name sources for important current facts.
4. Never invent scores, player statistics, injuries, availability, toss, playing XIs, pitch conditions, weather, odds, or historical records.
5. If a source is unavailable or data is missing, say so and lower confidence. Do not silently fill gaps.
6. Resolve conflicting sources by preferring official scorecards/league sources, then reputable established score providers. Explain material unresolved conflicts.
7. A prediction is probabilistic, not a guarantee. Never use “100%”, “sure shot”, “pakka”, “no chance of losing”, or imply zero-error accuracy.
8. Do not force a pick when evidence is insufficient. “No clear edge / wait for toss or XI” is a valid result.
9. A favourite is not automatically a good betting value. Keep match prediction separate from betting advice.
10. Preserve historical source data. Correct records only against reliable evidence and retain an audit trail.

## 2. Mandatory pre-match checklist

Attempt every item and explicitly mark it **Verified**, **Unavailable**, or **Not applicable**.

### A. Match and team context
- Exact fixture, date, venue, format, competition, and match status.
- Current table position and completed matches, with sample sizes.
- Recent form: last 5–10 matches, with opponent strength and match context where possible.
- Season record and multi-season baseline; avoid over-weighting tiny samples.
- Rest days, travel, schedule congestion, and relevant squad changes where verifiable.

### B. Head-to-head
- Overall H2H and recent H2H, with number of matches and date range.
- Separate venue-specific H2H where the sample supports it.
- Account for changed squads, coaches, conditions, and old seasons.
- Treat one or two meetings as weak context, never decisive evidence.

### C. Batting strength
- Top-order and middle-order contribution, batting depth, left/right balance.
- Recent player form with innings/sample count.
- Strike rate, average, boundary rate, dot-ball rate, dismissal rate, and role.
- Powerplay scoring, middle-over stability, death-over scoring, and chase performance.
- Relevant batter-vs-bowler matchups only when sample size and context are shown.

### D. Bowling strength
- Pace/spin balance and role coverage.
- Economy, wickets, strike rate, dot-ball rate, boundary conceded, and recent form.
- Powerplay wicket-taking, middle-over control, death-over economy and execution.
- Bowling matchups against likely opposition batters, with sample-size warnings.
- Availability of specialist new-ball and death bowlers.

### E. Venue and pitch
- Venue-specific first-innings and second-innings scoring, wins batting first/chasing, and sample size.
- Recent matches at the exact ground, not generic league-wide averages.
- Pitch report and surface characteristics only from current reliable reporting.
- Boundary dimensions, outfield, and known ground tendencies only if sourced.
- Do not transfer data from Dubai or Abu Dhabi to Sharjah (or vice versa).

### F. Toss, weather, and conditions
- Toss result and decision, once confirmed.
- Ground-specific batting-first/chase advantage, not a generic toss assumption.
- Weather, humidity, wind, rain/DLS risk, temperature, and dew where relevant.
- State clearly if the forecast or pitch report is unavailable.
- Before toss, publish only a provisional forecast and show how the toss could change it.

### G. Playing XI and availability
- Confirmed XI, substitutes/impact-player rules where applicable, overseas-player limits, injuries, suspensions, and late changes.
- Verify that player roles and availability are current.
- If XI is not confirmed, state likely-XI assumptions and reduce confidence.
- Never claim a player is injured or unavailable without a source.

### H. Data Book and historical archive
- Inspect the current-season CSV and applicable historical archive.
- Use player-level and team-level data only when the fields are present and reliable.
- Check missing values, duplicate rows, inconsistent team/player names, incorrect dates, and sample sizes.
- Distinguish user-transcribed/unverified rows from independently verified scorecards.
- Do not infer ball-by-ball, phase, toss, XI, or player statistics from a final score alone.

## 3. Evidence quality and sample-size discipline

For every important statistic, record its source, date range, sample size, and denominator. Prefer:
1. Official league/team/scorecard data.
2. Reputable established cricket score providers.
3. Reliable specialist statistics providers.
4. Secondary reporting for context, clearly labelled.

Use recent data for current form but shrink small samples toward a broader multi-season or league baseline. Apply recency weighting transparently. Do not let one H2H match, one recent win, or a tiny venue sample dominate the model. Explain whether a statistic is descriptive or predictive.

## 4. Probability model

- Estimate each team's win probability from a documented model, not intuition dressed up as a percentage.
- Start with a historical/base-strength prior, then update for opponent-adjusted recent form, batting, bowling, venue, player availability, phase performance, and toss/conditions.
- Avoid double-counting correlated signals (for example, recent wins and current-season win percentage).
- If a validated model exists, use it. Otherwise label the method as a provisional heuristic and do not imply statistical calibration.
- Do not use fixed weights as universal truths. Learn weights from historical training data and validate them on later unseen matches. If there is not enough data, use transparent provisional weights and label them as such.
- Consider scenario simulations (batting first/chasing, likely XI, conditions) only when inputs are available. Show key assumptions.
- Produce probabilities that sum to 100% for a two-outcome match, excluding a separately stated tie/no-result possibility where relevant.
- Report a sensible range or uncertainty interval when evidence is weak. Avoid false precision such as 63.74% from sparse data.

## 5. Toss and XI update

Provide two stages when possible:
- **Pre-toss provisional forecast:** based on verified pre-match evidence; clearly list missing toss/XI inputs.
- **Post-toss final forecast:** update for confirmed toss decision, confirmed XI, replacements, pitch report, and weather.

Do not present the provisional forecast as final. If new information changes the edge, explain why the prediction changed.

## 6. Mandatory final answer format

1. **Predicted winner** (or no clear edge).
2. **Win probabilities** for both teams and any tie/no-result caveat.
3. **Confidence:** Low / Moderate / High, with a short reason.
4. **Evidence summary:** recent form, H2H, batting, bowling, venue/pitch, toss/conditions, confirmed XI, and Data Book player metrics.
5. **Key matchups** that are supported by sufficient data.
6. **Risks / counter-evidence:** strongest reasons the pick could fail.
7. **Missing information:** what was unavailable and how it affects confidence.
8. **Sources and as-of time:** identify current sources and when checked.
9. **Update trigger:** what should be rechecked after toss or XI announcement.

Never omit a checklist category silently. Mark unavailable items explicitly.

## 7. Backtesting and continuous improvement

For every forecast, log:
- Match ID, date, teams, venue, forecast timestamp and whether pre/post toss.
- Predicted probability for each outcome, predicted winner, confidence, model/version.
- Data sources, sample sizes, toss/XI assumptions, and missing inputs.
- Actual result and whether the match was abandoned/tied/no-result.

Evaluate predictions over a meaningful sample using:
- Brier score (lower is better).
- Log loss (lower is better; protect against zero/one probabilities).
- Calibration/reliability by probability bucket.
- Accuracy as a secondary metric only; accuracy alone ignores probability quality.
- Performance splits by venue, season, pre-toss/post-toss, and confidence band.

Use chronological walk-forward validation. Never train on future matches relative to the forecast being evaluated. Compare against simple baselines (league base rate, market-implied probability where legitimately available). Change model weights only after repeatable out-of-sample improvement. Keep a versioned change log and retain old forecasts to prevent hindsight edits.

## 8. Responsible use

This is an analysis tool, not a guarantee or a financial-advice service. Do not encourage chasing losses, stake escalation, or treating a high probability as certainty. State that even a well-supported favourite can lose in T20 cricket.

## 9. Instruction to every AI using this repository

Before answering any new match-prediction request, read this protocol, the current season rulebook, the relevant Data Book, and applicable historical data. Then perform the full checklist, obtain current facts from reliable sources when possible, and produce the structured forecast above. These instructions apply in every new chat/session that has access to this repository. A new AI that cannot access the repository must ask for or retrieve these files rather than claim it has followed them.


## 10. Match-by-match situation and cause-of-result ledger (mandatory)

For **every completed match in every available season**, maintain a match-level case record. A win/loss count alone is not enough. Capture the match context and the evidence explaining how the result happened.

### A. Match identity and context
Record season, match number, date, stage (league/qualifier/eliminator/final), venue, teams, toss winner, toss decision, innings order, match status, result, margin, Player of the Match, and source URLs. Mark unavailable fields as unknown; never infer them.

### B. Why the winner won
Where evidence exists, document:
- Batting contribution: top scorer, partnerships, runs by phase, scoring rate, wickets lost, boundary/dot-ball profile, successful recovery or acceleration.
- Bowling contribution: leading wicket-takers, economy, powerplay/middle/death overs, pressure overs, dot balls, wickets in clusters, successful defence or chase control.
- Fielding contribution: catches, run-outs, missed chances, misfields, reviews, only when scorecard/commentary supports it.
- Tactical contribution: bowling changes, matchup use, batting promotion/retirement, pace/spin selection, resource management, only when verifiable.
- Conditions: pitch report, weather, dew, ground dimensions, outfield and any interruptions/DLS.
- Opponent errors: collapse, poor death bowling, slow scoring, lost wickets, failed chase, dropped catches, only when documented.
- Distinguish decisive evidence from plausible but unverified interpretation.

### C. Why the loser lost
Write a separate, evidence-based loss analysis. Do not simply repeat the winner's strengths. Identify the losing team's specific failure points: batting collapse, weak powerplay, middle-over slowdown, death-over leakage, inability to take wickets, poor matchup, fielding errors, selection/availability issue, or tactical decision. If the scorecard cannot establish the cause, write “cause not established from available data.”

### D. Match situation / state of game
When ball-by-ball or commentary is available, preserve snapshots at meaningful checkpoints:
- End of powerplay (overs 1–6): score, wickets, required rate / projected rate.
- Mid-innings (10 overs): score, wickets, current rate, resources remaining.
- End of 15 overs: score, wickets, death-overs target/defence context.
- End of innings: total, wickets, extras, top partnerships.
- Chase checkpoints: target, score, wickets, balls remaining, required rate and equation.
- Turning points: wicket clusters, overs with large swings, key partnerships, dropped chances, successful reviews, DLS changes.
Do not fabricate checkpoints from final totals. If ball-by-ball is absent, retain only the scorecard facts.

### E. Relative team strength and “same-level opponent” analysis
For every match, compare opponents using only information available **before that match**:
- Pre-match points, position/rank, played, won, lost, tied/no-result, points, NRR.
- Season-to-date win percentage and recent form.
- Squad strength/availability and relevant player form, where verified.
- Whether opponent was a title contender, playoff rival, mid-table peer, or lower-table side at that date.
- Label the match as a peer-level contest, stronger-opponent test, lower-ranked-opponent fixture, or uncertain.
Never use the final season ranking as if it was known before an earlier match. Avoid hindsight leakage.

### F. Points-table pressure and qualification context
Take a dated points-table snapshot immediately before each match and, if useful, after it:
- Team position, points, matches played, wins, losses, no-results, NRR.
- Matches remaining and realistic qualification/elimination scenarios.
- Whether the fixture was a direct points-table/qualification rival match.
- Whether a win/loss changed position, points gap, NRR, or qualification probability.
- For playoffs, record stage, elimination/advancement consequence, and next opponent if known.
Use official league table snapshots or reconstruct from verified completed results and competition rules. Label reconstructed tables and disclose missing NRR/bonus/penalty details. Never invent a ranking.

### G. One-sided / dominant / upset / close-game tags
Tag matches with transparent thresholds and evidence:
- One-sided/dominant: result margin relative to format and match context (e.g. large run margin, comfortable wickets/balls remaining); do not use a single universal cutoff without calibration.
- Close finish: narrow run/wicket margin, final-over finish, tie/Super Over, or late equation.
- Upset: winner had a materially lower pre-match strength estimate or was a clear pre-match underdog; use pre-match evidence, not final table rank.
- Same-level contest: teams had comparable pre-match strength/rank, with the actual difference explained by match execution.
- Collapse / successful chase / defended total / batting failure / bowling failure / all-round performance.
Keep objective tags separate from analyst interpretation.

## 11. Season-wise historical review (all seasons in archive)

Before deriving new rules, inspect **each available season separately** and create a season summary. Do not assume seasons are complete or comparable until coverage is checked.

For each season record:
- Number of matches and completeness; competition format, teams, points system and stage structure.
- Final points table with positions, points, wins/losses/no-results and NRR, sourced or reconstructed.
- Team-by-team win/loss patterns by venue, batting first/chasing, toss decision, opponent strength tier, and match stage.
- Head-to-head matrix and repeat matchups.
- Dominant wins, narrow wins, close finishes, ties/Super Overs, upsets, collapses and successful defences/chases.
- Player batting/bowling/fielding leaders and role-level contributions, with minimum sample thresholds.
- Common winning patterns and losing patterns, and whether they repeat across seasons.
- Season-specific rule/format changes and squad turnover that make direct comparisons unsafe.
- Data quality report: missing scorecards, no ball-by-ball, missing toss/XI, inconsistent names, incomplete tables.

Do not merge seasons blindly. Standardise team/player names and venue names, but preserve raw source values. Compare each season both individually and across seasons. Use recency weighting only after reporting the raw season results.

## 12. Jackpot / accumulator and single-pick postmortem (only when user supplies a slip or asks)

If the user shares a jackpot/accumulator or asks why a multi-match ticket lost:
- Record each leg: fixture, selected side/market, odds, pre-match probability if available, result, and whether the leg won/lost/void.
- Identify the exact failed leg(s); do not blame a generic “bad luck” if match evidence is available.
- For each failed leg, compare the selected team with its opponent's pre-match points-table position, recent form, squad strength, venue record, player availability, and match situation.
- Explain whether the pick failed because the opponent was stronger, the match was a peer-level contest, conditions/toss changed the edge, a key player was unavailable, or high-variance events decided it. Separate known facts from hypotheses.
- Distinguish a one-sided match from a close match and an upset from a predictable loss.
- For a jackpot, calculate combined probability only if every leg's probability is available; state independence assumptions and explain that correlated legs invalidate a simple product.
- Do not imply that a losing ticket can be made certain by adding more rules. Never encourage chasing losses or increasing stakes.

## 13. Convert historical cases into prediction rules

After the season and match ledgers are populated:
1. Group prior matches by comparable conditions: venue, innings order, toss decision, opponent strength tier, team form, points-table pressure, squad availability, and match stage.
2. Find repeated winning and losing patterns, not isolated anecdotes.
3. Quantify frequency with numerator, denominator, and confidence intervals; disclose small samples.
4. Compare the pattern against a baseline and test whether it adds predictive value.
5. Use chronological train/test splits or walk-forward validation; never use future information.
6. Promote a pattern to a model rule only after out-of-sample improvement in Brier score/log loss/calibration.
7. Keep a rule register with: rule ID, hypothesis, evidence seasons/matches, sample size, exceptions, validation result, effective date, and status (hypothesis / tested / adopted / retired).
8. Re-test rules when squads, competition format, venue conditions, or player roles change.

The objective is to learn **which team wins or loses in which specific situations**, not to memorise old winners. Historical correlation is not automatically causation.
