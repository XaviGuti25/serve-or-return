<p align="center">
  <img src="assets/cover.png" alt="Serve or Return? How surface shapes what wins in men's professional tennis" width="820">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/LightGBM-gradient%20boosting-2E7D32" alt="LightGBM">
  <img src="https://img.shields.io/badge/SHAP-explainability-B8402F" alt="SHAP">
  <img src="https://img.shields.io/badge/Tableau-storytelling-E97627?logo=tableau&logoColor=white" alt="Tableau">
  <img src="https://img.shields.io/badge/data-ATP%201991--2026-16213A" alt="Data">
</p>

# Serve or Return?

**How surface shapes what wins in men's professional tennis.**

Tennis wisdom says the serve rules on grass and returners thrive on clay. This project tests that with 35 years of ATP match data (1991–2026, 91,919 matches). It combines descriptive analytics, a machine-learning model per surface and SHAP explainability to measure **how much of winning comes from the serve and how much from the return** on grass, hard and clay. The results are presented as a Tableau story.

Final project for the *Visual Analytics* course, BSc in Mathematical Engineering in Data Science, Universitat Pompeu Fabra (2026).

---

## Key findings

| | Grass | Hard | Clay |
|---|:---:|:---:|:---:|
| **Serve share of the model's explanation (SHAP)** | **62%** | **57%** | **51%** |
| Service games held | 81.2% | 78.0% | 73.1% |
| Aces per match | 9.1 | 8.2 | 5.0 |
| Return points won | 34.8% | 36.5% | 39.2% |
| Sets decided by a tiebreak | 20.4% | 17.3% | 13.8% |

1. **The surface decides the balance.** The serve explains 62% of the model's predictions on grass and almost exactly half on clay. The 95% bootstrap intervals do not overlap.
2. **Clay devalues the serve more than it rewards the return.** Big servers fall from 58% wins on grass to 53% on clay, and players with weak serves rise from 40% to 50%. Elite returners with a solid serve win 62–66% everywhere.
3. **The return pays most on hard courts.** Novak Djokovic, the best returner of the era, has the best hard-court record in the dataset: 84.8% over 811 matches.
4. **The model explains real rivalries.** With skills frozen at the end of 2008, it gives Federer 71% against Nadal on grass, 48% on hard and 33% on clay. That is the same order as the real head-to-head (3–1, 11–9, 2–14). SHAP shows why: Federer's serve on grass (+0.53) and Nadal's return on clay (−0.71).

<p align="center"><img src="assets/fig_share.png" alt="Serve vs return share by surface and by period" width="900"></p>
<p align="center"><img src="assets/fig_matchup.png" alt="Federer vs Nadal: prediction and SHAP explanation" width="900"></p>

<details>
<summary><b>More figures</b></summary>
<br>
<p align="center"><img src="assets/fig_surfaces.png" alt="Match statistics by surface" width="900"></p>
<p align="center"><img src="assets/fig_players.png" alt="Win rate by player type and surface" width="900"></p>
</details>

---

## Method

```
Raw ATP matches ──► Cleaning ──► 2 rows per match ──► Surface/season adjustment ──► Pre-match skills ──► LightGBM per surface ──► SHAP
   112,768          91,919        183,838 rows         serve_adj, return_adj        last 40 matches      5-fold CV, AUC ≈ 0.70      serve vs return
```

- **Data.** [Jeff Sackmann's ATP match database](https://github.com/JeffSackmann/tennis_atp), 1991–2026. The cleaning removes Davis Cup and the Olympics, carpet courts, retirements and walkovers, and matches with missing or inconsistent statistics.
- **Return stats from serve stats.** The source only has serve statistics. A player's return points are exactly his opponent's serve points, so return stats are derived from the opponent's columns.
- **Fair comparison.** Every statistic is taken relative to the average for its surface and season. This keeps surface and era effects out of player skill.
- **No leakage.** Inside a single match, serve and return are two views of the same points and already reveal the winner. So each player is described by his *pre-match* serve and return skill: his rolling average over his previous 40 matches on that surface (`shift(1)`, at least 5 matches).
- **Model.** Players are labelled A/B at random. The features are A's serve advantage and A's return advantage over B. There is one LightGBM classifier per surface, evaluated with 5-fold cross-validation, and a logistic-regression baseline.

  | Surface | Matches | AUC | Accuracy |
  |---|---:|---:|---:|
  | Grass | 6,375 | 0.688 | 63.2% |
  | Hard | 43,592 | 0.710 | 65.2% |
  | Clay | 26,397 | 0.688 | 63.6% |

- **Explainability.** TreeExplainer SHAP values are summed in absolute value to give the serve/return share per surface, with bootstrap confidence intervals. They are also used per player and per matchup.

## Tableau story

[`tableau/serve_or_return.twbx`](tableau/serve_or_return.twbx) is a packaged workbook with 7 dashboards and a 7-point story in two acts:

1. **What the data shows:** surfaces → player types → clay & Djokovic
2. **What the model says:** serve vs return share → players → Federer vs Nadal → conclusions

Open it with [Tableau Public](https://public.tableau.com/app/discover) (free) or Tableau Desktop.

## Repository structure

```
├── notebooks/
│   ├── 01_data_eda.ipynb       # loading, cleaning, player-match table, EDA
│   └── 02_model_shap.ipynb     # pre-match skills, LightGBM, SHAP, exports for Tableau
├── data/
│   ├── raw/                    # ATP matches 1991–2026 (one CSV per season)
│   └── processed/              # tables used by Tableau
├── models/                     # trained LightGBM models (grass, hard, clay)
├── tableau/serve_or_return.twbx
├── docs/
│   ├── report.pdf              # 3-page project report
│   └── slides.pdf              # presentation
└── assets/                     # figures for this README
```

## Run it

```bash
git clone https://github.com/XaviGuti25/serve-or-return.git
cd serve-or-return
pip install -r requirements.txt
jupyter notebook
```

Run `01_data_eda.ipynb` first. It rebuilds the large intermediate tables (`player_matches.csv`, `matches_clean.csv`), which are not stored in the repo because of their size. Then run `02_model_shap.ipynb`.

## Limitations

- The model only knows serve and return skill. Fitness, mental strength, ranking and form are left out on purpose, because the goal is explanation, not prediction.
- Grass has far fewer matches than hard or clay.
- Player groups (big servers, elite returners) depend on a top-15% threshold.
- In the matchup check, the model picked the real head-to-head leader in 7 of 9 surface matchups. Both misses were near 50%.

## Credits and license

- Match data: **Jeff Sackmann / Tennis Abstract**, [tennis_atp](https://github.com/JeffSackmann/tennis_atp), licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The data in `data/` and anything derived from it (processed tables, models, Tableau workbook) is shared under the same license, for non-commercial use.
- Code (notebooks): [MIT License](LICENSE).

**Author:** Xavier Gutiérrez Arnau · [GitHub](https://github.com/XaviGuti25) · [LinkedIn](https://www.linkedin.com/in/xavier-gutierrez-arnau)
