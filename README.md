# ILT20 Rulebook and Data Book

This repository contains the season-specific ILT20 rulebook, the 2026 match Data Book, and the historical archive.

## Mandatory prediction process

Every AI assistant or analyst using this repository must read and follow:

1. [AGENTS.md](AGENTS.md) — repository-wide instructions for AI tools.
2. [UNIVERSAL_PREDICTION_PROTOCOL.md](UNIVERSAL_PREDICTION_PROTOCOL.md) — mandatory evidence checklist, probability discipline, final forecast format, and backtesting standard.
3. [ILT20_Rulebook_2026.md](ILT20_Rulebook_2026.md) — 2026 season-specific rules and data limitations.
4. [ILT20_Data_Book_2026.csv](ILT20_Data_Book_2026.csv) — current-season match records.
5. [ILT20-International-League.zip](ILT20-International-League.zip) — historical archive; preserve original contents.

Model-specific instruction files:
- [Claude](CLAUDE.md)
- [Gemini](GEMINI.md)
- [GitHub Copilot](.github/copilot-instructions.md)

## Required prediction checks

Every forecast must assess recent form, head-to-head, batting strength, bowling strength, venue and pitch, toss and weather/dew, confirmed playing XI and availability, and player-level Data Book statistics. Each item must be marked verified, unavailable, or not applicable. Never invent missing data.

## Accuracy and uncertainty

No T20 prediction can be guaranteed or perfect. Report probabilities only with a transparent method, sample sizes, sources, uncertainty, and counter-evidence. Use chronological out-of-sample backtesting (including Brier score, log loss, and calibration) before claiming a model is reliable. A “no clear edge” conclusion is acceptable.

## Data integrity

Do not overwrite the historical archive. Distinguish user-transcribed results from independently verified scorecards. Do not infer toss, XI, player-level, or innings-phase statistics from final scores alone.
