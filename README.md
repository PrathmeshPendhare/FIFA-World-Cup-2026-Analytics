# FIFA World Cup 2026 — Match & Team Analysis

I built this project to explore and analyze all **104 matches** of the **FIFA World Cup 2026** played across the USA, Mexico, and Canada. My goal was to take a raw dataset and walk through the full analysis workflow using **Excel**, **Python**, and **Power BI**.

![Dashboard Preview](FIFA_DASHBOARD.png)

## What I Did in Each Tool

* **Microsoft Excel:** Cleaned the raw dataset of 104 matches and 80+ columns. Fixed broken UTF-8 text characters (like team and player names), checked for duplicates, and added a `match_winner` column using an `IF` formula to cover regular time, extra time, and penalty shootouts.
* **Python (Pandas & NumPy):** Combined home and away match records in Jupyter Notebook to get team-level stats across 208 appearances. Calculated total goals, goals conceded, goal difference, and compared actual goals against Expected Goals (`xG`) to see which teams finished their chances best.
* **Power BI:** Built an interactive dashboard using DAX measures (`Total Matches`, `Total Goals`, `Avg Goals per Match`, `Total Yellow Cards`, and `Champion Team`) along with filters for tournament stage and host country.

## Main Findings

* **Overall Numbers:** 308 goals were scored across 104 matches (an average of **2.96 goals per match**), along with 268 yellow cards.
* **Champions:** **Spain** won the tournament after beating Argentina 1–0 in extra time in the Final, conceding only **1 goal** across all 8 matches.
* **Top Scoring Teams:** **England** and **France** scored the most goals (20 each), with England outperforming their `xG` by +6.54 goals.
* **Host Countries:** The **USA** hosted 80 matches (76.92%), while **Canada** had the highest scoring rate at **3.45 goals per match**.

## Files in This Repository

* `FIFA_wc2026_CLEANED.xlsx` — Cleaned match-level dataset.
* `wc2026_analysis.ipynb` — Python notebook with data exploration and team summaries.
* `team_performance_summary.csv` — Team-level summary exported from Python.
* `FIFA-World-Cup-2026-Analytics.pbix` — Power BI dashboard file.
* `FIFA_DASHBOARD.png` — Screenshot of the final dashboard.
