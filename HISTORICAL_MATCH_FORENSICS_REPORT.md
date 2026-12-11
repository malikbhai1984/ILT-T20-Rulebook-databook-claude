# ILT20 Historical Match Forensics Report

**Source analysed:** uploaded `ILT20-International-League.zip` (the repository's historical archive).  
**Seasons:** 2022/23, 2023/24, 2024/25, 2025/26.  
**Analysis date:** 11 December 2026.  
**Status:** Match-by-match ledger and pre-match points-table timeline generated from the archive. This is a scorecard/checkpoint forensic pass, not a full ball-by-ball commentary audit.

## 1. What was extracted

- 134 scorecard-summary rows across the four season CSVs.
- Two 2022/23 league fixtures abandoned before a ball was bowled were absent from the scorecard CSVs. They were added as fixture-only records from the ILT20 season results archive: Match 16 (Gulf Giants v Abu Dhabi Knight Riders, 25 Jan 2023) and Match 18 (Gulf Giants v MI Emirates, 27 Jan 2023). Both sides received one point; no toss or innings data exists for those fixtures.
- One 2022/23 partial no-result fixture (Match 17, Dubai Capitals 17/4 after 5 overs v Sharjah Warriorz) is present in the scorecard file.
- One 2025/26 regulation tie decided by Super Over is present (Match 8: Gulf Giants 179/5, Desert Vipers 179/9; Desert Vipers recorded as Super Over winner).
- Final ledger therefore contains **136 fixture rows**: 134 archive scorecard rows + 2 added no-ball abandoned fixtures.
- **816 pre-match table snapshot rows**: six teams × 34 fixtures × four seasons. These snapshots show all six teams' rank, P/W/L/NR/abandoned, points, NRR, last-five form, remaining league fixtures and top-four gap before each fixture.

Files in `ILT20_HISTORICAL_FORENSICS_DATA.zip`:
- `MATCH_FORENSICS_2022-23.csv` through `MATCH_FORENSICS_2025-26.csv` — one row per fixture, including match checkpoints, pre/post standings for both teams, H2H, venue records, opponent tier, match tags, turning-point evidence, winner/loser evidence, jackpot/favourite-loss/one-sided data where available.
- `POINTS_TABLE_TIMELINE_2022-23.csv` through `POINTS_TABLE_TIMELINE_2025-26.csv` — all six teams' pre-match table position for every fixture.
- `DATA_DICTIONARY_AND_LIMITS.txt` — methods, definitions and limitations.

## 2. Points-table reconstruction method

Points were reconstructed from the season's match list using:
- Win = 2 points.
- No result = 1 point to each team.
- Abandoned before a ball = 1 point to each team (for 2022/23 Matches 16 and 18).
- Super Over tie: recorded Super Over winner receives the win points; the other side receives no win points, consistent with the published final table.
- League standings only determine pre-playoff position; playoff results do not change the league table.
- Ranking order: points, wins, then NRR. Ties are preserved where these are identical.
- NRR was recomputed from innings runs and overs, charging a side bowled out with its full innings allocation and excluding no-result/abandoned fixtures. Reduced-overs innings use their recorded allocation.

The reconstructed points, ordering and NRR match the published season tables to three decimal places. One 2022/23 table source's W/L/NR labels appear inconsistent with the individual fixture results: the fixture reconstruction gives Gulf Giants 7W-1L-2 NR/abandoned (not 7W-2L-1 NR), and the same two no-ball abandoned fixtures are independently listed in the official stats/results archive. The ledger preserves the actual fixture-by-fixture statuses and combines NR/abandoned only in the summary table. The official points rules are 2 for a win and 1 for a no-result/abandonment.

## 3. Final league tables reconstructed from scorecards

### 2022/23
| Pos | Team | P | W | L | NR / abandoned | Pts | NRR |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Gulf Giants | 10 | 7 | 1 | 2 | 16 | +1.258 |
| 2 | Desert Vipers | 10 | 7 | 3 | 0 | 14 | +0.399 |
| 3 | MI Emirates | 10 | 5 | 4 | 1 | 11 | +1.059 |
| 4 | Dubai Capitals | 10 | 4 | 5 | 1 | 9 | -0.386 |
| 5 | Sharjah Warriorz | 10 | 3 | 6 | 1 | 7 | -0.522 |
| 6 | Abu Dhabi Knight Riders | 10 | 1 | 8 | 1 | 3 | -1.784 |

### 2023/24
| Pos | Team | P | W | L | NR / abandoned | Pts | NRR |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | MI Emirates | 10 | 6 | 4 | 0 | 12 | +1.469 |
| 2 | Gulf Giants | 10 | 6 | 4 | 0 | 12 | +0.386 |
| 3 | Abu Dhabi Knight Riders | 10 | 5 | 5 | 0 | 10 | -0.084 |
| 4 | Dubai Capitals | 10 | 5 | 5 | 0 | 10 | -0.203 |
| 5 | Desert Vipers | 10 | 4 | 6 | 0 | 8 | -0.010 |
| 6 | Sharjah Warriorz | 10 | 4 | 6 | 0 | 8 | -1.608 |

### 2024/25
| Pos | Team | P | W | L | NR / abandoned | Pts | NRR |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Desert Vipers | 10 | 7 | 3 | 0 | 14 | +0.141 |
| 2 | Dubai Capitals | 10 | 6 | 4 | 0 | 12 | -0.234 |
| 3 | MI Emirates | 10 | 5 | 5 | 0 | 10 | +0.805 |
| 4 | Sharjah Warriorz | 10 | 5 | 5 | 0 | 10 | -0.349 |
| 5 | Gulf Giants | 10 | 4 | 6 | 0 | 8 | -0.230 |
| 6 | Abu Dhabi Knight Riders | 10 | 3 | 7 | 0 | 6 | -0.229 |

### 2025/26
| Pos | Team | P | W | L | NR / abandoned | Pts | NRR |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Desert Vipers | 10 | 8 | 2 | 0 | 16 | +0.438 |
| 2 | MI Emirates | 10 | 7 | 3 | 0 | 14 | +0.676 |
| 3 | Dubai Capitals | 10 | 5 | 5 | 0 | 10 | +0.578 |
| 4 | Abu Dhabi Knight Riders | 10 | 4 | 6 | 0 | 8 | -0.559 |
| 5 | Gulf Giants | 10 | 3 | 7 | 0 | 6 | -0.310 |
| 6 | Sharjah Warriorz | 10 | 3 | 7 | 0 | 6 | -0.815 |

### Champions and runners-up
| Season | Champion | Runner-up | Final result |
|---|---|---|---|
| 2022/23 | Gulf Giants | Desert Vipers | Gulf Giants won by 7 wickets |
| 2023/24 | MI Emirates | Dubai Capitals | MI Emirates won by 45 runs |
| 2024/25 | Dubai Capitals | Desert Vipers | Dubai Capitals won by 4 wickets |
| 2025/26 | Desert Vipers | MI Emirates | Desert Vipers won by 46 runs |

**Important historical lesson:** league-table leader and eventual champion are not always the same. In 2024/25 Desert Vipers topped the league table but Dubai Capitals won the final. League position is context, not a guaranteed playoff outcome.

## 4. Cross-season team strength (archive's four-season aggregate)

| Team | Played | Won | Lost | Win % | Win % 2024/25+ | Bat first win % | Chase win % | Titles |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Desert Vipers | 47 | 30 | 17 | 63.8% | 72.0% | 45.0% | 76.0% | 1 |
| MI Emirates | 47 | 27 | 20 | 57.4% | 54.2% | 56.0% | 59.1% | 1 |
| Dubai Capitals | 47 | 24 | 22 | 52.2% | 56.5% | 40.9% | 62.5% | 1 |
| Gulf Giants | 43 | 22 | 21 | 51.2% | 35.0% | 35.0% | 68.2% | 1 |
| Sharjah Warriorz | 42 | 16 | 25 | 39.0% | 40.9% | 21.1% | 57.1% | 0 |
| Abu Dhabi Knight Riders | 42 | 14 | 28 | 33.3% | 36.4% | 32.0% | 35.3% | 0 |

This table includes league and playoff appearances in the archive's team summary, so match counts vary by how far a team advanced. These are retrospective descriptive rates, not pre-match probabilities. The `2024/25+` column is more recent but has smaller sample size.

## 5. Head-to-head records in the archive

| Team A | Team B | H2H | 2024/25+ A-B | Last 5 (old→new) | Chase % |
|---|---|---:|---:|---|---:|
| Abu Dhabi Knight Riders | Desert Vipers | 3-5 / 8 | 1-3 | A B B B A | 62.5% |
| Abu Dhabi Knight Riders | Dubai Capitals | 2-8 / 10 | 1-4 | B B B B A | 30.0% |
| Abu Dhabi Knight Riders | Gulf Giants | 4-3 / 7 | 3-1 | B A B A A | 57.1% |
| Abu Dhabi Knight Riders | MI Emirates | 1-8 / 9 | 1-4 | B A B B B | 55.6% |
| Abu Dhabi Knight Riders | Sharjah Warriorz | 4-4 / 8 | 2-2 | B A B A B | 75.0% |
| Desert Vipers | Dubai Capitals | 4-6 / 10 | 2-4 | B B B A A | 80.0% |
| Desert Vipers | Gulf Giants | 7-3 / 10 | 4-0 | A A A A A | 77.8% |
| Desert Vipers | MI Emirates | 6-4 / 10 | 4-2 | B A B A A | 40.0% |
| Desert Vipers | Sharjah Warriorz | 8-1 / 9 | 5-0 | A A A A A | 75.0% |
| Dubai Capitals | Gulf Giants | 3-6 / 9 | 2-2 | A B A B A | 77.8% |
| Dubai Capitals | MI Emirates | 5-5 / 10 | 1-3 | B A B B B | 40.0% |
| Dubai Capitals | Sharjah Warriorz | 2-5 / 7 | 2-2 | B B B A A | 85.7% |
| Gulf Giants | MI Emirates | 5-4 / 9 | 2-2 | B A B A B | 66.7% |
| Gulf Giants | Sharjah Warriorz | 5-3 / 8 | 2-2 | A B A A B | 50.0% |
| MI Emirates | Sharjah Warriorz | 6-3 / 9 | 2-3 | A B B A B | 55.6% |

The H2H table has only 7–10 matches per pairing. Treat it as a modest adjustment, not a standalone pick. Squad turnover, venue, current form, role availability and match stage can change the matchup.

## 6. Situational patterns from the archive's own rulebook

These are source-derived descriptive results from the ZIP's `rulebook.md` and `data/*.csv`. They are not all independently recalibrated in this update.

### Match-level environment (131 full-over/no-DLS decided matches in the source analysis)
- Chase wins: **61.1%**; batting-first wins: **38.9%**.
- Average first innings: **162.3**.
- Toss winner won **58.8%** overall.
- Toss winner chose to field in **120/131 (91.6%)**; when choosing field, toss winner won **60.8%**. When choosing bat first, toss winner won **36.4%** (n=11).
- Archive describes home-side wins as **47.3%** (n=91), so there is no broad home-advantage signal in this dataset.

### First-innings score bands and chase results
| First innings score | Matches | Chasing team won |
|---|---:|---:|
| 140 or less | 30 | 90.0% |
| 141–155 | 18 | 77.8% |
| 156–170 | 29 | 79.3% |
| 171–185 | 28 | 35.7% |
| 186–200 | 15 | 26.7% |
| 201–220 | 6 | 33.3% |
| 221+ | 5 | 0% |

The source's “170 line” is a useful hypothesis: up to 170, chasing was frequent; above 170, defence became more successful. But each band is a small sample and ground, team, wickets, toss and conditions still matter. Do not apply a single threshold as a universal law.

### Venue patterns
| Ground | Matches | Median first innings | Chase win % | Toss winner win % |
|---|---:|---:|---:|---:|
| Dubai International Stadium | 60 | 163 | 63.3% | 65.0% |
| Zayed Stadium (Abu Dhabi) | 44 | 168 | 54.5% | 50.0% |
| Sharjah Stadium | 27 | 162 | 66.7% | 59.3% |

Ground-specific score bands in the source show that 181+ was chased in 5/13 at Dubai, 2/16 at Abu Dhabi and 1/6 at Sharjah. Samples are small, especially by band. Do not infer pitch condition for a future match without a current pitch report.

### Team matchup and style
- Desert Vipers: 30/47 wins (63.8%) in archive aggregate; chase win rate 76.0%.
- MI Emirates: 27/47 (57.4%); batting-first win rate 56.0%, the strongest batting-first rate in the team table.
- Dubai Capitals: 24/47 wins (52.2%), 1 other tie/no-result category.
- Gulf Giants: 22/43 (51.2%); source shows a decline to 35.0% in 2024/25 onward.
- Sharjah Warriorz: 16/42 (39.0%); batting-first win rate 21.1%, chase win rate 57.1%.
- Abu Dhabi Knight Riders: 14/42 (33.3%); chase win rate 35.3%.

### Favourite, recent momentum and pressure
- The archive defines “form favourite” as a team whose season-to-date win rate was at least 15 percentage points higher than its opponent; it is **not bookmaker odds**.
- Under that definition, favourite won **35/67 (52.2%)**. When the favourite chased it won 22/36 (61.1%); when it batted first it won 13/31 (41.9%).
- The source reports that the team winning its previous match won its next match 48% of the time; a team losing its previous match won its next 51%. Recent momentum alone is therefore weak in this sample.
- The ledger records each team's rank, points, NRR and last-five form before each fixture. The full six-team table timeline is provided separately, so the opponent's level and qualification pressure can be evaluated without using future standings.

## 7. Jackpot and favourite-loss forensic findings

### Jackpot subset
- `data/jackpots.csv` contains **28** match records where the archive model's eventual winner fell to 25% or lower at some point.
- Archive rulebook reports 28/131 = about **21%**; this is model-defined “jackpot”, not a betting guarantee.
- By venue: Dubai 16/60 (26.7%), Abu Dhabi 7/44 (15.9%), Sharjah 5/27 (18.5%).
- `Jackpot_Postmortem` in the match ledger preserves the lowest win-probability, match-state text, winner method and approximate jackpot field for every matched record.

### Favourite losses
- `data/fav_loss_reasons.csv` contains **29** postmortems. This is one more than the 28 rows in `jackpots.csv`; the two source sheets do not map one-to-one and should not be silently reconciled.
- The source rulebook groups 18/29 (62%) as a chasing favourite collapsing and 11/29 (38%) as a defending favourite being chased down.
- Recorded chase-favourite failure signals: wicket cluster (3+ wickets in 18 balls) 12/29; 2+ wickets in one over 10/29; set batter (30+) dismissed 9/29; late/last-over pressure 7/29.
- Recorded defending-favourite reversal signals: 18+ run over in 6/11; death-over hitting in 5/11; partnership with no wicket in 3/11; 200+ target chased in 2/11.
- These counts can overlap: one match may have several signals. They are not mutually exclusive causal shares.

### One-sided records
- `data/oneside.csv` contains **59** tagged one-sided matches.
- The source narrative says “46%”; 59/131 is 45.0%. This denominator/rounding discrepancy is flagged for audit, not silently corrected.
- The ledger preserves each one-sided row's innings-break favourite, model percentage and rating gap.

## 8. What “why winner won / why loser lost” can and cannot mean here

**Available in the ZIP:** innings totals, wickets, overs, toss, winner, margin, Player of the Match, score at 6/10/15 overs for each innings, plus subset-specific jackpot/favourite-loss/one-sided postmortems.

**Not available in the ZIP:** raw ball-by-ball deliveries/commentary, complete match-by-match batter scorecards, complete match-by-match bowler figures, fielding error logs, current pitch reports, weather/dew observations, confirmed XIs/injury records. `batters.csv` and `bowlers.csv` are aggregate player tables across the archive, not per-match contributions.

Therefore:
- Every ledger row gives a scorecard-supported outcome explanation and checkpoint-based phase context.
- Where a 2+ wicket phase cluster appears, it is labelled as a checkpoint signal, not an exact over/ball turning point.
- For the 28 jackpot / 29 favourite-loss cases, the additional source postmortem is preserved.
- A generic final-score difference is not presented as proof that a particular player or tactical decision caused the result.
- Player of the Match is recorded, but player-level causal attribution requires full match scorecards or ball-by-ball data.

## 9. Data integrity issues and limitations

1. Two 2022/23 no-ball abandoned fixtures were missing from the season match CSV; they have been inserted into the ledger with no toss/innings data. A published 2022/23 W/L/NR breakdown conflicts with the fixture-level count for Gulf Giants; this is explicitly flagged rather than copied.
2. One 2022/23 no-result match had partial play (17/4 after 5 overs); it is not a win or loss and is excluded from NRR.
3. 2025/26 Match 8 was tied in regulation and decided by Super Over; it must not be treated as a normal chase/defence.
4. 2023/24 Match 30 is an 18-over reduced-overs fixture in the scorecard summary; the source `method` field is blank, so the exact DLS method metadata is not supplied.
5. Jackpot list has 28 rows while favourite-loss postmortem list has 29.
6. One-sided list has 59 rows while the rulebook narrative reports 46%; 59/131 = 45.0%.
7. Player aggregates are not match-specific. No batter/bowler contribution is inferred for individual fixtures.
8. The historical ZIP covers 2022/23–2025/26 only. The repository's separate 2026/27 `ILT20_Data_Book_2026.csv` has 25 user-transcribed results and is explicitly unverified in its current rulebook. It is kept separate and is not included in this historical ZIP ledger.

## 10. Prediction-rule promotion policy

Use this ledger to ask: “When a team at rank/points/NRR X played an opponent of level Y at venue Z, batting first/chasing under match-state S, what happened?” Do not use the result alone.

A historical pattern becomes an adopted prediction rule only after:
- repeated evidence across matches/seasons;
- explicit sample size and denominator;
- separation by venue, innings order, stage and opponent strength;
- chronological walk-forward validation (no future leakage);
- measurable out-of-sample improvement in Brier score, log loss and calibration;
- exceptions and data limitations recorded.

The source rulebook's patterns are useful hypotheses, not guaranteed outcomes. No 100% or “sure-shot” prediction is possible in T20 cricket.

## 11. External validation and source notes

- ILT20 season archive and final tables: https://ileaguet20.com/season-archive/ (2022/23 W/L/NR label conflict noted above).
- ILT20 official stats/results archive for 2022/23 Match 16/18: https://internationaleaguet20.com/stats/2023/
- Contemporary report confirming Match 16 points shared and table movement: https://www.khaleejtimes.com/sports/cricket/ilt20-match-abandoned-in-dubai-due-to-rain
- Archive's internal analytical source: `rulebook.md`, `data/seasons.csv`, `data/matches_*.csv`, `data/playoffs.csv`, `data/h2h_detail.csv`, `data/teams.csv`, `data/grounds_deep.csv`, `data/chase_bands.csv`, `data/jackpots.csv`, `data/fav_loss_reasons.csv`, `data/oneside.csv`.
