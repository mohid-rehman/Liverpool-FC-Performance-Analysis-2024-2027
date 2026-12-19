# A Quantitative Analysis of Liverpool FC's Early-Season Performance Trajectories (2024/25–2026/27)
*Author:* Mohid Rehman  
*Tools:* Python, pandas, matplotlib  
*Data Source:* FBref Premier League Match Logs (N = 45 matches)

## Overview
This study evaluates Liverpool FC's opening 15 Premier League fixtures across three consecutive seasons (*2024/25, **2025/26, and **2026/27*), segmenting each 15-match window into two periods:
* *Phase 1 (Opening Period):* Matches 1–5
* *Phase 2 (Subsequent Period):* Matches 6–15

By normalizing points and goalscoring metrics per fixture, the analysis compares within-season momentum and cross-season performance trajectories across managerial transitions.

## Key Findings

| Season | Phase (Matches) | Record (W–D–L) | Total Points | PPG | GF / Game | GA / Game |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| *2024/25* | Phase 1 (1–5) | 4–0–1 | 12 | *2.40* | 2.00 | 0.20 |
| *2024/25* | Phase 2 (6–15) | 7–3–0 | 24 | *2.40* | 2.10 | 1.20 |
| *2025/26* | Phase 1 (1–5) | 5–0–0 | 15 | *3.00* | 2.20 | 1.00 |
| *2025/26* | Phase 2 (6–15) | 2–2–6 | 8 | *0.80* | 1.30 | 1.90 |
| *2026/27* | Phase 1 (1–5) | 2–3–0 | 9 | *1.80* | 1.40 | 0.80 |
| *2026/27* | Phase 2 (6–15) | 5–2–3 | 17 | *1.70* | 1.40 | 1.10 |

* *2024/25 Consistency:* Liverpool maintained an identical *2.40 PPG* across both phases, pairing strong early defensive solidity (0.20 GA/G) with steady attacking output.
* *2025/26 Mid-Autumn Drop:* After starting 5–0–0 (*3.00 PPG), Liverpool fell by 73.3% to **0.80 PPG* across Matches 6–15 due to a simultaneous decline in goals scored (2.20 to 1.30 GF/G) and spike in goals conceded (1.00 to 1.90 GA/G).
* *2026/27 Stability:* Under new management, Liverpool demonstrated low variance between Phase 1 (*1.80 PPG) and Phase 2 (1.70 PPG*), finishing the 15-match window with 26 points.

## Repository Contents
* Liverpool_FC_Early_Season_Analysis_Revised.pdf — Full research report with visualizations and methodology.
* liverpool_45_matches.csv — Consolidated match-level dataset sourced from FBref.
* Liverpool_project.ipynb — Jupyter Notebook used to clean match logs, compute phase averages, and generate figures.
*
