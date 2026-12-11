# ILT20 2026 Season Rulebook — v1

## Scope and source discipline
This is a separate season-specific rulebook. Preserve the historical archive ZIP and its original rulebook/data (2022–23 through 2025–26). The new 2026 dataset is stored in `ILT20_Data_Book_2026.csv`.

The first 25 completed results in the new file were transcribed from the score list supplied in the conversation. They are not independently verified ball-by-ball scorecards. Do not infer toss, playing XI, player statistics, powerplay splits, pitch, weather, or odds where these were not supplied. Update or correct rows only against a reliable scorecard.

## Current-season snapshot after Match 25
- Completed matches: 25.
- MI Emirates: 6 wins, 2 losses from 8.
- Sharjah Warriorz: 3 wins, 6 losses from 9.
- Sharjah Warriorz at Sharjah in this season: 2 wins, 4 losses from 6.
- Latest MI Emirates vs Sharjah Warriorz meeting (6 Dec, Match 20): MI Emirates won by 6 wickets while chasing 168.
- Sharjah Warriorz won its latest two completed matches in the supplied list (against Dubai Capitals and Abu Dhabi Knight Riders).
- MI Emirates lost its latest completed match in the supplied list (against Gulf Giants).

Percentages must always show denominator and sample size. MI Emirates' 6/8 = 75%; Sharjah Warriorz' 3/9 = 33.3%; Sharjah Warriorz Sharjah-venue sample 2/6 = 33.3%. These are early-season descriptive rates, not stable long-run probabilities.

## Preliminary preview: Match 26, 11 Dec 2026
Sharjah Warriorz vs MI Emirates — Sharjah Cricket Stadium.

**Early winner lean: MI Emirates.** Indicative range 58–62%, low-to-moderate confidence only; not a guaranteed or 85%+ pick.

Evidence:
1. MI Emirates have won 6 of 8 completed matches (75%) in the supplied 2026 results.
2. Sharjah Warriorz have won 3 of 9 (33.3%).
3. MI Emirates won the only 2026 head-to-head supplied so far by 6 wickets, chasing 168.
4. Sharjah Warriorz's supplied 2026 Sharjah-venue record is 2 wins in 6 matches (33.3%).
5. Counter-signal: Sharjah Warriorz have won their last two completed games; recent momentum is improving.
6. Missing inputs: toss, confirmed XI, overseas-player availability, injuries, pitch report, weather/dew, market odds and full historical ground/H2H scorecard extraction. Reassess after these arrive.

## New 2026 rules — provisional, test before promotion
1. **Current season form:** use completed 2026 matches as a live update, but shrink small samples toward historical multi-season baseline. Never treat 6/8 or 3/9 as a true long-run team strength.
2. **Venue separation:** keep Dubai, Sharjah and Abu Dhabi separate. Do not transfer Dubai scoring/chase rates to Sharjah.
3. **H2H sample control:** one meeting is context only, not a decisive H2H rule. Here the one supplied meeting favors MI Emirates.
4. **Recent momentum:** latest 2–3 results can adjust the estimate modestly, not override season-long and historical evidence.
5. **Chase/defend and toss:** calculate only after toss and full scorecard details are available. No toss advantage claims from incomplete records.
6. **Innings phase signals:** add powerplay, middle and death overs when sourced; do not backfill estimates from final scores.
7. **Player availability:** confirmed XI, role, overseas status and injury information must be checked before final pick.
8. **Odds/value:** compare model probability with bookmaker implied probability (remove overround where both sides' odds are available). A strong favourite is not automatically a value bet.
9. **Confidence calibration:** never label a result “pakka” or 85%+ without a sufficiently large, out-of-sample calibrated record. Record predicted probability and outcome to measure Brier score/calibration.
10. **Jackpot/accumulator:** no guaranteed jackpot. Calculate theoretical return only from supplied stake and decimal odds; explain combined probability and bookmaker conditions.

## Match update workflow
After each match finishes:
- Verify final scorecard and result.
- Add one match row to `ILT20_Data_Book_2026.csv`.
- Update team W/L, venue, batting-first/chase/defend, innings totals, H2H and player/phase tables only where data exists.
- Record pre-match pick, probability, odds if supplied, toss/XI assumptions and actual outcome.
- Review prediction error; promote a new rule only after repeated evidence and adequate sample.
- Keep original historical archive untouched; append new season records separately.

## Update log
- 2026-12-11: Created separate 2026 databook with 25 supplied completed scorecards and this season-specific provisional rulebook. Match 26 preview leans MI Emirates; pending toss and XI.


## Mandatory AI prediction standard
All AI assistants and analysts using this repository must follow `UNIVERSAL_PREDICTION_PROTOCOL.md` and repository-wide `AGENTS.md` before making any match prediction. The protocol requires evidence-based review of recent form, H2H, batting, bowling, venue/pitch, toss, weather/dew, confirmed XI/player availability, and player-level Data Book statistics. Missing information must be disclosed; unsupported statistics must never be guessed. Forecast probabilities and confidence must reflect sample size and validation quality. No prediction may be described as guaranteed or perfect. Maintain forecast logs and evaluate with chronological out-of-sample backtesting.

The protocol is the cross-chat/cross-AI source of truth. Model-specific instruction files (such as `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md`) point back to it.
