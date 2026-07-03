# Liverpool FC 2025/26 Player Performance Analysis

A data analysis project examining Liverpool FC's 2025/26 Premier League season using player-by-match statistics, aimed at identifying performance trends, underperformance relative to role expectations, and potential squad planning implications.

## Objectives
This analysis addresses four core questions:
1. Which Liverpool players underperformed relative to role expectations this season?
2. What do individual player statistics look like at the season and match level?
3. Which players show statistical patterns suggesting specific development or training focus areas?
4. Which players present risk profiles consistent with potential squad turnover?

## Data
Player-by-match statistics covering the full 2025/26 Premier League season — all 20 teams, 380 matches, 11,492 records — filtered to Liverpool FC players for this analysis.

**Source**: [data.world — Makeover Monday 2026W22](https://data.world/makeovermonday/2026w22-arsenal-2526-champions)

## Methodology
1. **Data cleaning** — resolved formatting inconsistencies in age and match-score fields, derived home/away and goal-differential indicators, validated for missing values, parsed date fields
2. **Filtering & aggregation** — isolated Liverpool player records; calculated season totals and per-90-minute rates to enable fair comparison across players with differing playing time
3. **Contextual enrichment** — merged position and age data to support like-for-like comparisons
4. **Visualization** — constructed comparative bar charts, scatterplots, and time-series trend lines to surface patterns across the squad and across the season

Full implementation: `LFC_25_26_analysis.ipynb`

## Key Findings
Liverpool finished the season in 5th place (Arsenal won the title), so findings are framed as *relative underperformance*, not absolute failure.

- **Florian Wirtz** logged substantial minutes but modest per-90 goal and assist output relative to his role — flagged for further review; expected-goals (xG) data was unavailable, so underperformance cannot be fully distinguished from variance
- **Mohamed Salah** recorded a lower season minutes total than historical norms, but the underlying pattern is intermittent sharp dips rather than a sustained decline — more consistent with rotation or fitness management than a diminished role
- **Andrew Robertson** held the lowest minutes share among established starters; combined with age, this presents the clearest transfer-market risk profile identified in the data

## Limitations
- No expected-goals (xG/xA) data — limits ability to separate underperformance from natural variance
- No injury, fitness, or contract data — training-need and transfer-market conclusions are inferential, based on statistical patterns, not confirmed causes
- Single-season scope — no year-over-year trend comparison

## Tools
Python (pandas, matplotlib, seaborn), Google Colab

## Visualizations
*The following are examples of a few players analyzed in this project, illustrating the contrast in playing-time patterns across the squad.*
<img width="760" height="405" alt="Minutes_played_per_Match_Week" src="https://github.com/user-attachments/assets/494f3aa3-4832-4d19-9eb1-3ca45ac3392a" />

*Van Dijk's near-constant 90-minute presence contrasts with the volatile, dip-driven patterns of Wirtz and Salah — both show intermittent sharp drops in playing time rather than a steady decline.*
