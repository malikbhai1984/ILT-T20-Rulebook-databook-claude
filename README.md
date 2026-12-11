# ILT20 Rulebook and Data Book

This repository contains the season-specific ILT20 rulebook, the 2026 match Data Book, historical season tables and the match-forensics framework.

## Mandatory prediction process

Every AI assistant or analyst using this repository must read and follow:

1. [AGENTS.md](AGENTS.md) — repository-wide instructions for AI tools.
2. [UNIVERSAL_PREDICTION_PROTOCOL.md](UNIVERSAL_PREDICTION_PROTOCOL.md) — mandatory evidence checklist, probability discipline, match situation analysis, final forecast format, and backtesting standard.
3. [HISTORICAL_SEASON_REVIEW.md](HISTORICAL_SEASON_REVIEW.md) — four completed seasons' league tables, finals, playoff examples, and evidence-qualified historical lessons.
4. [MATCH_FORENSICS_LEDGER.md](MATCH_FORENSICS_LEDGER.md) and [MATCH_FORENSICS_LEDGER_TEMPLATE.csv](MATCH_FORENSICS_LEDGER_TEMPLATE.csv) — one-row-per-match forensic record structure.
5. [ILT20_Rulebook_2026.md](ILT20_Rulebook_2026.md) — 2026 season-specific rules and data limitations.
6. [ILT20_Data_Book_2026.csv](ILT20_Data_Book_2026.csv) — current-season match records.
7. [ILT20-International-League.zip](ILT20-International-League.zip) — historical archive; preserve original contents.

Model-specific instruction files:
- [Claude](CLAUDE.md)
- [Gemini](GEMINI.md)
- [GitHub Copilot](.github/copilot-instructions.md)

## Required prediction checks

Every forecast must assess recent form, H2H, batting strength, bowling strength, venue and pitch, toss and weather/dew, confirmed playing XI and availability, player-level statistics, pre-match points-table position/NRR, opponent strength tier, qualification pressure, and comparable historical match situations. Each item must be marked verified, unavailable, or not applicable. Never invent missing data.

## Match outcome learning

For every completed match, separately record why the winner won and why the loser lost, the match-state turning points, table position before the match, points/NRR, opponent level, playoff/qualification stakes, and whether it was one-sided, close, or an upset. Use scorecards and commentary to support causal explanations. Do not infer causes from final scores alone.

## Accuracy and uncertainty

No T20 prediction can be guaranteed or perfect. Report probabilities only with a transparent method, sample sizes, sources, uncertainty, and counter-evidence. Use chronological out-of-sample backtesting (including Brier score, log loss, and calibration) before claiming a model is reliable. A “no clear edge” conclusion is acceptable.

## Data integrity

Do not overwrite the historical archive. Distinguish user-transcribed results from independently verified scorecards. Do not infer toss, XI, player-level, phase or match-state statistics from final scores alone. Never use final-season standings as pre-match ranking for an earlier fixture.
