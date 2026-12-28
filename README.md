# Pro Kabaddi League Analytics (Seasons 1–10)

**Tools & Libraries:** Python (`pandas`, `numpy`, `plotly`, `scipy`) · Google Colab & Kaggle  
**Dataset:** [kabaddiPy](https://github.com/kabaddiPy/kabaddiPy) official compiled PKL stats — Seasons 1–10 (2014 – Mar 2024), 12 teams, 1,064 matches  
**Column Profile:** [`DATA_PROFILE.md`](DATA_PROFILE.md)

> **Data Integrity Note:** The widely circulated Kaggle "all seasons" CSV is corrupted (all 10 seasons are copies of Season 10, with 1,233 of 1,370 rows duplicated). All match results used in this project were sourced from kabaddiPy's clean official match records.

## 1. Project Overview

A Pro Kabaddi League (PKL) franchise's analytics team needs evidence-based insights for squad-building, auction strategy, and match preparation. This project analyzes 10 seasons of PKL data (2014–2024) to examine how scoring and competitiveness have evolved, which franchises are most successful and consistent, how heavily teams rely on star players, whether home advantage exists, and whether **raiding (attack)** or **tackling (defence)** correlates more strongly with winning matches.

## 2. Business Questions

1. How have scoring, margins, and tie rates changed across Seasons 1–10?
2. Which teams are the most successful and most consistent? Who won each final?
3. Who are the top all-time point scorers, and how dependent are teams on their star players?
4. Is there a measurable home-court advantage in PKL?
5. Does raiding (attack) or tackling (defence) correlate more strongly with winning?

## 3. Dataset Summary

The analysis uses 8 CSV files originally uploaded from a local machine in Google Colab (`from google.colab import files; uploaded = files.upload()`) and read directly with `pandas.read_csv()`. In the Kaggle version of the notebook, the same 8 CSV files are loaded from `/kaggle/input/datasets/subhadiptalukdar/pro-kabaddi-league-analytics/`:

| Dataset | Rows | Columns | Grain | Description |
|---|---:|---:|---|---|
| `pkl_matches_s1_s10.csv` | 1,064 | 13 | Match | Match results, dates, stages, venues, team scores, winner, and margin |
| `pkl_player_match_points.csv` | 13,737 | 8 | Player × Match | Points scored per player per match with team and role |
| `all_seasons_player_stats_rounded.csv` | 1,636 | 43 | Player × Season | Season totals, ranks, and per-match averages |
| `PKL_AggregatedTeamStats.csv` | 116 | 56 | Team × Season | Aggregate raid/tackle points, all-outs, and success % |
| `AllSeasons_AllTeams_RaiderSuccessRate.csv` | 840 | 13 | Raider × Season | Total/successful raids and success rate (S5+) |
| `AllSeasons_AllTeams_DefenderSuccessRate.csv` | 988 | 18 | Defender × Season | Total/successful tackles and success rate (S5+) |
| `ALL_Raider_Skills_Merged.csv` | 98 | 15 | Skill × Season | Wide-format raiding skill counts per team |
| `ALL_Defensive_Skills_Merged.csv` | 118 | 16 | Skill × Season | Wide-format defensive skill counts per team |

*Season sizes: Seasons 1–4 featured 8 teams (60 matches/season); Seasons 5–10 expanded to 12 teams (137–138 matches/season).*

## 4. Repository Structure

```text
pro-kabaddi-league-analysis/
├── Data/
│   ├── pkl_matches_s1_s10.csv
│   ├── pkl_player_match_points.csv
│   ├── all_seasons_player_stats_rounded.csv
│   ├── PKL_AggregatedTeamStats.csv
│   ├── AllSeasons_AllTeams_RaiderSuccessRate.csv
│   ├── AllSeasons_AllTeams_DefenderSuccessRate.csv
│   ├── ALL_Raider_Skills_Merged.csv
│   └── ALL_Defensive_Skills_Merged.csv
│
├── Cleaned Data/
│   ├── clean_matches.csv
│   ├── clean_player_match.csv
│   ├── clean_player_stats.csv
│   ├── clean_team_agg.csv
│   ├── clean_raider_sr.csv
│   ├── clean_defender_sr.csv
│   ├── clean_raider_skills.csv
│   └── clean_defensive_skills.csv
│
├── Notebooks/
│   ├── pro-kabaddi-league-data-analytics-Colab.ipynb
│   └── pro-kabaddi-league-data-analytics-Kaggle.ipynb
│
├── DATA_PROFILE.md
└── README.md
```

* **`Data/`**: Raw CSV datasets uploaded locally in Google Colab (and mirrored in Kaggle inputs).
* **`Cleaned Data/`**: All 8 cleaned, standardized, and validated CSV outputs exported from the notebook, ready for dashboarding and reporting.
* **`Notebooks/`**: Contains both versions of the analysis notebook:
  * `pkl_eda_Colab.ipynb`: End-to-end Google Colab notebook (local upload, cleaning, EDA, validation tests, and CSV export).
  * `pkl_eda_Kaggle.ipynb`: Kaggle-adapted version reading from `/kaggle/input/...` and saving outputs to `/kaggle/working/`.
* **`DATA_PROFILE.md`**: Column-level schema and metadata profile for the PKL datasets.
* **`README.md`**: Project overview, business questions, methodology, validation summary, key findings, and recommendations.

## 5. Data Cleaning & Preparation

All 8 DataFrames were stored in a unified dictionary (`datasets`) and cleaned systematically:

* **Drop Empty & Unnamed Columns:** Removed all-empty and trailing `Unnamed:` columns across all 8 files (`3` columns dropped from `raider_sr`, `9` columns dropped from `defender_sr`).
* **Duplicate Removal:** Checked and removed exact duplicate rows across all tables (`11` duplicate rows removed from `player_match`, reducing it from `13,737` to `13,726` rows).
* **Team Name Standardization:** Applied a mapping dictionary across `matches`, `player_match`, `team_agg`, `raider_sr`, `defender_sr`, and `player_stats` (e.g., `Dabang Delhi` → `Dabang Delhi K.C.`, `U.P. Yoddha` → `U.P. Yoddhas`, `Gujarat Fortunegiants` → `Gujarat Giants`) to yield exactly **12 distinct teams**.
* **Venue Cleaning:** Mapped inconsistent stadium spellings into clean city names (e.g., `NSCI`/`SVP` → `Mumbai`, `THYAGARAJ` → `Delhi`, `NETAJI` → `Kolkata`, `SHERATON` bio-bubble → `Bengaluru`) using a keyword lookup.
* **Date Parsing & Summary Row Filtering:** Parsed `match_date` to datetime across `matches` and `player_match`, dropped `season = "all"` summary rows from `team_agg` (`116` → `104` rows), and cast `season` to integer.
* **Long-Format Match Reshaping:** Reshaped `matches` (1,064 rows) into a long **team-match** table (`team_matches`, **2,128 rows** — 2 rows per match) with `points_for`, `points_against`, and `result` (`W`/`L`/`T`), plus `total_points`, `is_close_game` (`margin <= 3`), and `is_tie`.
* **Success-Rate & Typo Fixes:** Stripped `%` strings from `raider_sr` and `defender_sr`, recomputed numeric success rates directly from `Successful / Total` counts to avoid corrupted values, and fixed the typo `'Unsuccessful Tackes'` → `'Unsuccessful Tackles'` in `defensive_skills`.
* **Missing Role Imputation:** Filled blank `player_role` values in `player_match` using `player_id` mapped from `player_stats` (`player_position_name`), assigning remaining blanks to `'Unknown'` (**0 missing values remaining**).

## 6. Exploratory Data Analysis (EDA)

Interactive visualizations were generated using **Plotly Express** (`template='plotly_white'`):

* **Season Trends:** Line chart of **Average Total Points per Match by Season** (S1–S10) and grouped bar chart of **Close Games (Margin ≤ 3) & Tie % by Season**.
* **Teams:** Horizontal bar chart of **All-Time Win %**, color-coded by **season-to-season consistency** (standard deviation of win % in percentage points).
* **Players:** Horizontal bar chart of the **Top 10 All-Time Point Scorers (S1–S10)** and calculation of **star dependence** (average share of a team's points scored by its top 2 players per match).
* **What Wins:** **Pearson correlation (`r`)** analysis and horizontal bar chart comparing season win % against `Tackle Success %`, `Tackle Points / Match`, `Raid Success %`, `Raid Points / Match`, and `Points Conceded / Match`.

## 7. Data-Validation & Statistical Tests

### A. Data-Validation Tests

All 5 automated integrity and reconciliation checks passed:

| # | Test | Result | Status |
| --- | --- | --- | --- |
| 1 | No duplicated matches across seasons (`match_date`, teams, scores) | **0 duplicates** | **PASS** |
| 2 | Finals winners match known champion list (S1–S10) | **10/10 matched** | **PASS** |
| 3 | `winner` consistent with match scores (`Tie` when equal) | **0 mismatches** | **PASS** |
| 4 | Sum of player points ≤ team score per team-match | **1 / 2,094 exceptions** | **PASS** |
| 5 | Distinct teams after name standardization | **12 teams** | **PASS** |

### B. Statistical Hypothesis Tests

Executed in Python using `scipy.stats` on the cleaned dataset (along with a Q-Q plot for normality):

| # | Test | Key Metric / Result | p-value | Conclusion |
| --- | --- | --- | --- | --- |
| 1 | **Welch t-test** — Scoring S1–4 vs. S5–10 | **61.9** vs. **68.4** pts/match (`t = -8.567`) | `1.95e-16` | **Reject H₀** — S5–10 average scoring is significantly higher |
| 2 | **Binomial Test** — Home advantage (50% baseline) | **156 / 333** home wins (**46.8%**) | `0.2731` | **Fail to reject H₀** — No significant home advantage |
| 3 | **Shapiro-Wilk Test** — Normality of match totals (+ Q-Q plot) | `W = 0.9881`, skew = **0.44** | `0.0000` | **Reject H₀** — Match totals are slightly right-skewed / non-normal |
| 4 | **Pearson Correlation** — Win % vs. Tackle points / match | `r = 0.50` (`0.497`) | `0.0000` | **Reject H₀** — Significant positive correlation |
| 5 | **Pearson Correlation** — Win % vs. Raid points / match | `r = 0.20` (`0.199`) | `0.0434` | **Reject H₀** — Weak positive correlation |
| 6 | **Pearson Correlation** — Win % vs. Points conceded / match | `r = -0.57` (`-0.570`) | `0.0000` | **Reject H₀** — Significant negative correlation |
| 7 | **Chi-square Test** — Tie rate across seasons (season × tie) | `chi2 = 3.195`, `dof = 9` | `0.9561` | **Fail to reject H₀** — Tie rate is consistent across seasons |

## 8. Key Findings

### 1. Scoring Evolution, Close Games & Ties
* **Higher-Scoring Game:** Average total points per match dipped from **68.2 (S1)** to **59.1–60.4 (S2–S4)**, then climbed steadily to **72.0 in S9 and S10**. Seasons 5–10 average **68.4 points/match** vs. **61.9** in S1–4 (Welch t-test, `t = -8.567`, `p = 1.95e-16`).
* **Distribution & Competitiveness:** Match totals are slightly right-skewed (`skew = 0.44`, Shapiro-Wilk `W = 0.9881`, `p = 0.0000`, confirmed via Q-Q plot). Roughly **34%** of matches are decided by 3 points or fewer, and tie rates remain stable across seasons (**6.7%–11.7%**, Chi-square `chi2 = 3.195`, `dof = 9`, `p = 0.9561`).

### 2. Team Success, Consistency & Champions
* **All-Time Win % Leaders:** **U Mumba (53.8%)**, **Gujarat Giants (52.5%)**, and **Patna Pirates (52.5%)** lead the league. **Tamil Thalaivas (29.1%)** and **Telugu Titans (29.2%)** sit at the bottom.
* **Consistency:** **Tamil Thalaivas** are the most consistently low-performing team (`std = 10.0 pp`), while **Puneri Paltan** are the most volatile (`std = 21.5 pp`), swinging from bottom-of-table finishes to champions.
* **Champions (S1–S10):** S1 Jaipur Pink Panthers · S2 U Mumba · **S3–S5 Patna Pirates (3-peat)** · S6 Bengaluru Bulls · S7 Bengal Warriors · S8 Dabang Delhi K.C. · S9 Jaipur Pink Panthers · S10 Puneri Paltan.

### 3. Top Players & Star Dependence
* **All-Time Top Scorers (S1–S10):** **Pardeep Narwal (1,236 pts)** leads by a wide margin, followed by **Maninder Singh (1,021)**, **Rahul Chaudhari (953)**, **Naveen Kumar (819)**, and **Pawan Kumar (747)**.
* **High Star Dependence:** On average, a team's **top-2 scorers account for 67.7%** of its points in a match, creating significant injury and form risk.

### 4. Home Advantage
* Across **333 decisive home games**, home teams won **156 matches (46.8%)** (Binomial test, `p = 0.2731`). There is **no statistically significant home advantage** in PKL, largely due to the caravan format and neutral/bio-bubble venues.

### 5. What Wins Kabaddi Matches: Defence vs. Attack
* **Defence is the strongest predictor of winning:**

| Metric | Pearson r | p-value |
| --- | ---: | ---: |
| **Tackle Success %** | **0.665** | `0.0000` |
| **Points Conceded / Match** | **-0.570** | `0.0000` |
| **Tackle Points / Match** | **0.497** | `0.0000` |
| Raid Success % | 0.294 | `0.0429` |
| Raid Points / Match | 0.199 | `0.0434` |

* Stopping opponents (tackle efficiency and limiting points conceded) correlates far more strongly with season win % than raw raiding volume.

## 9. Recommendations

1. **Prioritize Defenders at Auction:** Tackle success % (`r = 0.665`) and limiting points conceded (`r = -0.570`) are the strongest drivers of winning, yet raiders traditionally command the highest auction bids—creating market inefficiency for smart franchises.
2. **Reduce Star Dependence:** With **67.7%** of team points coming from just two players, invest in a reliable third scoring option and squad depth to protect against injuries.
3. **Train for Close Finishes:** With ~1 in 3 matches decided by 3 points or fewer, dedicate practice scenarios to do-or-die raids and super-tackle execution in the final 2 minutes.
4. **Ignore Home-Venue Bias:** Because there is no measurable home edge (**46.8% win rate**, Binomial `p = 0.2731`), prepare match tactics identically across home and away legs.
5. **Balance Scouting for Consistency:** Pair win % with season-to-season standard deviation when evaluating rosters; model long-term core continuity on Patna Pirates' S3–S5 dynasty.

## 10. Deliverables & Outputs

* **Notebooks (in `Notebooks/`):**
  * `Notebooks/pkl_eda_Colab.ipynb` (Google Colab version)
  * `Notebooks/pkl_eda_Kaggle.ipynb` (Kaggle version)
* **Cleaned CSV Outputs (8 files in `Cleaned Data/`):**
  * `clean_matches.csv` (1,064 rows)
  * `clean_player_match.csv` (13,726 rows)
  * `clean_player_stats.csv` (1,636 rows)
  * `clean_team_agg.csv` (104 rows)
  * `clean_raider_sr.csv` (840 rows)
  * `clean_defender_sr.csv` (988 rows)
  * `clean_raider_skills.csv` (98 rows)
  * `clean_defensive_skills.csv` (118 rows)
