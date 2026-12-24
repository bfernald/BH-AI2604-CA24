# Predicting World Cup Knockout Winners from Pre-Match Play
**BH-AI2604 · Capstone 20.1: Initial Report and Exploratory Data Analysis**

📓 **Notebook:** [m20_Capstone.ipynb](m20_Capstone.ipynb)

## Problem
Can player performance statistics from earlier FIFA 2026 World Cup matches, aggregated to the team level and excluding goals, predict which team advances past its next knockout match, and how do those probabilities compare with the betting odds?

### Why it matters
With ML/AI capabilities, the next decade will see business move from group performance metrics (like financial results) to individual performance metrics such as Expected Profit. Sport provides an early glimpse into this future. If it goes unanswered, organizations keep judging individuals by intuition instead of data. This analysis is a test case. If individual data can predict team results as well as a market of informed bettors, that's evidence individual-level measurement is worth building, in sports and in business.

### Changes since the problem statement (16.1)
- **Team level:** the model uses FIFA's team match totals. These equal the summed player stats in 94–100% of rows, so this is individual performance aggregated to the team.
- **No goals:** goals are left out of the features on purpose. Goals per 90 becomes a baseline instead, which tests whether the underlying play predicts results better than the headline number.
- **Lasso:** L1 logistic regression added for feature selection.
- **Data:** Belgium–Egypt dropped (FIFA's advanced stats are missing for both teams).

## Data
- `data/team_match_stats.csv` — per-team match statistics for all 104 matches, compiled from [FIFA match data](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/statistics).
- `data/team_match_results.csv` — results, who advanced, and closing betting odds from [FOX Sports](https://www.foxsports.com/soccer/fifa-world-cup/stats), converted to implied probabilities.

Used for non-commercial, educational purposes. The notebook reads these files from `data/`, or downloads them from this repository if they're missing.

## Approach
- **Cleaning:** merged stats with results (206 team rows, 103 matches); checked missing values and duplicates.
- **Features:** pre-match form from each team's *earlier* matches only. 30 features: 10 success rates (e.g. shots on target ÷ shots) and 20 per-90-minute volumes, including attempts allowed. Each match row is team minus opponent.
- **Walk-forward split (no random split):**
  - Train: group matchdays 2–3, draws removed (36 games, 72 rows).
  - Test: all 32 knockout games; target = who advanced.
- **Model:** L1 (Lasso) logistic regression, grid search over C with grouped 5-fold cross-validation (both rows of a match stay in the same fold).
- **Metrics:** accuracy (games called correctly) and log loss (quality of the probabilities).

## Results (32 knockout games)

| Model | Games right | Accuracy | Log loss |
|---|---|---|---|
| Dummy (always 50%) | 16 | 50.0% | 0.693 |
| Goals per 90 | 19 | 59.4% | 0.656 |
| Group points (CA16 baseline) | 20 + 4 ties | 67.2% | — |
| **Lasso logistic (goals-free)** | **23** | **71.9%** | **0.563** |
| Betting odds | 24 | 75.0% | 0.515 |

Lasso kept 3 of 30 features: completion rate of distributions under pressure, distributions under pressure per 90, and line-break completion rate under pressure.

![Model comparison](images/model_comparison.png)
![Features Lasso kept](images/lasso_selected_features.png)

## Findings
In the end, the models can do about as well as the betting market. This makes sense as the betting market is using its own models, and future games always have elements that deviate from history. As John Madden said, "That's why the game is played."

- **Recommended model: Lasso logistic.** SVC and KNN matched the betting odds (24 of 32), but they aren't as easy to understand. With only 32 games, the Lasso model's one-game gap is within the noise, and it gives managers something to look for.
- **What carries the signal:** line-break completion rate under pressure and distribution completion rate under pressure. Teams that get past defenders and move the ball successfully under pressure tend to win.
- **For managers:** these rates give something to watch and test before and during a game, to support them for their own team and hinder them for the opponent.
- **For business:** line breaks and distributions are analogous to handoffs and goal achievement, so the same approach can look at improving team performance.
- **Caveat:** 72 training rows and 32 test games; treat these as associations, not causes.

## Next steps
- Pull more match data to see if this works across global league play.
- Look at how these parameters show up in an expected-goals model by player, starting lineup, and team.

## Repository
```
m20_Capstone.ipynb    analysis notebook
data/                 source CSVs
images/               saved figures
```
