# ILT20 Historical Season Review and Situation-Based Casebook

**Purpose:** Build a searchable evidence base showing not only who won or lost, but the match circumstances, pre-match table position, opponent strength, qualification pressure, and evidence-backed reasons for each result.

**Evidence limitation:** This first edition is a verified-at-summary-level historical baseline using published season tables and final/playoff summaries. It is not a complete ball-by-ball match audit. The repository's historical ZIP is preserved, but its binary contents have not yet been parsed into individual match records in this workflow. Do not claim that every historical match has been fully reviewed until the match-by-match ledger is populated from the archive and reliable scorecards.

## 1. Season-by-season league table baseline

### 2022/23 (Season 1)
| Team | Played | Won | Lost | NR | Points | NRR | League position |
|---|---:|---:|---:|---:|---:|---:|---:|
| Gulf Giants | 10 | 7 | 2 | 1 | 16 | +1.258 | 1 |
| Desert Vipers | 10 | 7 | 3 | 0 | 14 | +0.399 | 2 |
| MI Emirates | 10 | 5 | 4 | 1 | 11 | +1.059 | 3 |
| Dubai Capitals | 10 | 4 | 5 | 1 | 9 | -0.386 | 4 |
| Sharjah Warriorz | 10 | 3 | 6 | 1 | 7 | -0.522 | 5 |
| Abu Dhabi Knight Riders | 10 | 1 | 8 | 1 | 3 | -1.784 | 6 |

Final: Gulf Giants beat Desert Vipers by 7 wickets. The league table leader won the title.

### 2023/24 (Season 2)
| Team | Played | Won | Lost | NR | Points | NRR | League position |
|---|---:|---:|---:|---:|---:|---:|---:|
| MI Emirates | 10 | 6 | 4 | 0 | 12 | +1.469 | 1 |
| Gulf Giants | 10 | 6 | 4 | 0 | 12 | +0.386 | 2 |
| Abu Dhabi Knight Riders | 10 | 5 | 5 | 0 | 10 | -0.084 | 3 |
| Dubai Capitals | 10 | 5 | 5 | 0 | 10 | -0.203 | 4 |
| Desert Vipers | 10 | 4 | 6 | 0 | 8 | -0.010 | 5 |
| Sharjah Warriorz | 10 | 4 | 6 | 0 | 8 | -1.608 | 6 |

Final: MI Emirates beat Dubai Capitals by 45 runs. MI Emirates and Gulf Giants were tied on points; NRR separated first and second. Dubai Capitals finished fourth in the league but reached the final and lost it.

### 2024/25 (Season 3)
| Team | Played | Won | Lost | NR | Points | NRR | League position |
|---|---:|---:|---:|---:|---:|---:|---:|
| Desert Vipers | 10 | 7 | 3 | 0 | 14 | +0.141 | 1 |
| Dubai Capitals | 10 | 6 | 4 | 0 | 12 | -0.234 | 2 |
| MI Emirates | 10 | 5 | 5 | 0 | 10 | +0.805 | 3 |
| Sharjah Warriorz | 10 | 5 | 5 | 0 | 10 | -0.349 | 4 |
| Gulf Giants | 10 | 4 | 6 | 0 | 8 | -0.230 | 5 |
| Abu Dhabi Knight Riders | 10 | 3 | 7 | 0 | 6 | -0.229 | 6 |

Final: Dubai Capitals beat Desert Vipers by 4 wickets. Desert Vipers topped the league but did not win the final. Sharjah Warriorz finished third in the tournament after reaching Qualifier 2: they beat MI Emirates in the Eliminator, then lost to Desert Vipers in Qualifier 2. This is a key example that league position and playoff match outcome must be modelled separately.

### 2025/26 (Season 4)
| Team | Played | Won | Lost | NR | Points | NRR | League position |
|---|---:|---:|---:|---:|---:|---:|---:|
| Desert Vipers | 10 | 8 | 2 | 0 | 16 | +0.438 | 1 |
| MI Emirates | 10 | 7 | 3 | 0 | 14 | +0.676 | 2 |
| Dubai Capitals | 10 | 5 | 5 | 0 | 10 | +0.578 | 3 |
| Abu Dhabi Knight Riders | 10 | 4 | 6 | 0 | 8 | -0.559 | 4 |
| Gulf Giants | 10 | 3 | 7 | 0 | 6 | -0.310 | 5 |
| Sharjah Warriorz | 10 | 3 | 7 | 0 | 6 | -0.815 | 6 |

Final: Desert Vipers beat MI Emirates by 46 runs. Desert Vipers led the league and converted that advantage into the title. Gulf Giants and Sharjah Warriorz were tied on 6 points; NRR separated fifth and sixth. This illustrates why position cannot be assessed from points alone.

## 2. Historical final outcomes

| Season | League leader | Champion | Final result | Lesson to test |
|---|---|---|---|---|
| 2022/23 | Gulf Giants | Gulf Giants | beat Desert Vipers by 7 wickets | League-leading strength aligned with final success |
| 2023/24 | MI Emirates | MI Emirates | beat Dubai Capitals by 45 runs | NRR decided top position; champion also won final |
| 2024/25 | Desert Vipers | Dubai Capitals | beat Desert Vipers by 4 wickets | League leader can lose the final |
| 2025/26 | Desert Vipers | Desert Vipers | beat MI Emirates by 46 runs | Strong league season can carry through playoffs |

Do not turn four finals into a strong universal probability rule. Four observations are a very small sample.

## 3. Early cross-season hypotheses (not yet adopted model rules)

1. **League position is context, not destiny.** The 2024/25 league leader lost the final; the 2023/24 fourth-place Dubai Capitals reached the final. Match-specific XI, form, conditions and execution still matter.
2. **NRR matters in table pressure.** In 2023/24 MI Emirates and Gulf Giants both had 12 points; NRR decided first place. In 2025/26 Gulf Giants and Sharjah Warriorz both had 6 points; NRR separated fifth and sixth.
3. **Playoff stage differs from league stage.** Sharjah Warriorz's 2024/25 Eliminator win over MI Emirates and Qualifier 2 loss to Desert Vipers must be recorded as separate high-pressure matches, not collapsed into season W/L.
4. **A team can be a strong league side but lose a knockout/final.** Treat tournament table strength and one-match knockout probability as related but distinct.
5. **Same points do not mean same strength.** NRR, opponent quality, venue, recent form and player availability add context.
6. **Do not infer causes from margins alone.** A 45-run or 46-run final margin identifies dominance in the result, not the exact tactical cause. Retrieve innings/ball-by-ball and player data before explaining why.

These are hypotheses from a small number of season-level summaries. They must be validated on the complete match ledger before changing probability weights.

## 4. Required match-level case ledger schema

Create one row per completed match, across all seasons, with at least:

- season, match_id, date, stage, venue, team_a, team_b, toss_winner, toss_decision, innings_order, score_a, score_b, result, margin, player_of_match
- pre_match_table_position_a/b, points_a/b, matches_played_a/b, wins_a/b, losses_a/b, NRR_a/b, matches_remaining_a/b
- pre_match_opponent_tier (stronger / peer / lower / unknown), recent_form_a/b, H2H_context
- top_scorer_a/b, leading_bowler_a/b, partnerships, powerplay/middle/death phase summaries, extras, fielding events, player availability
- pitch/weather/dew evidence, chase/defence context, turning_point, winner_reason_evidence, loser_reason_evidence
- dominant/close/upset/collapse/successful_chase/defended_total tags
- source_scorecard, source_table_snapshot, source_commentary, data_quality_flags, unknown_fields

All pre-match table positions must be from a dated snapshot before the match. A reconstructed table must be labelled as reconstructed and must use the competition's actual points and NRR rules. Never leak future results into historical pre-match context.

## 5. Points-table pressure tags

For each fixture, determine from the pre-match table:
- top-two race / playoff qualification race / mid-table / elimination danger / already qualified / eliminated / direct rival / unknown
- points needed for qualification only if the format and remaining fixtures permit a defensible calculation
- whether NRR pressure could change qualification or seeding
- whether teams were protecting a position or needing a high-margin win

Do not label a team “must-win” unless the table math supports it.

## 6. Match explanation template

For every match, write:
- **Why winner won:** evidence-backed batting, bowling, fielding, tactical and conditions factors.
- **Why loser lost:** distinct, evidence-backed failure points.
- **What was the pre-match situation:** table rank, points, NRR, opponent tier, form, qualification pressure.
- **What changed the match:** turning point(s), only with commentary/ball-by-ball evidence.
- **What can be learned for future predictions:** comparable situations, sample size, exceptions and confidence.
- **What is unknown:** missing XI/toss/pitch/player/phase data.

If the available record only contains final scores, explain the result margin and leave the cause unestablished.

## 7. Sources and provenance

Initial season tables and summaries in this document were cross-checked against published ILT20 season archive and results archive pages:
- https://ileaguet20.com/season-archive/
- https://ileaguet20.com/results-archive/

The repository's historical ZIP remains the primary archive to parse for full match-by-match coverage. The independent OpenCricket coverage page reports ball-by-ball coverage for 134 ILT20 matches across 2023–2026; check its coverage and licensing/access before relying on it:
- https://opencricketapi.com/coverage/international-league-t20

The current 2026 Data Book is a separate, user-transcribed dataset and must not be treated as independently verified ball-by-ball evidence. Its existing rows do not contain toss, XI, player scorecards, phase splits, or match-day points-table snapshots.

## 8. Update log

- Initial historical baseline added: four completed season tables and final-stage lessons.
- Full per-match “why won / why lost” audit remains a data-ingestion task; do not claim completion until each available historical scorecard and pre-match table snapshot has been processed.
