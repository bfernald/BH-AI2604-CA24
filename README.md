# Can Play Under Pressure Predict World Cup Winners?
**BH-AI2604 · Capstone 24.1: Final Report**

📓 **Notebook:** [m24_Capstone.ipynb](m24_Capstone.ipynb)

## Executive summary
Using only how teams played in their earlier 2026 World Cup matches, and leaving goals out entirely, a simple model picked the winner of **23 of the 32 knockout games**. The betting market picked 24. With only 32 games, that one-game gap is within normal chance variation, so the model did about as well as a market of informed bettors.

What made the difference was **how teams handle pressure**: moving the ball successfully when an opponent closes in, and getting the ball past lines of defenders while under pressure.

## Why it matters
With ML/AI capabilities, the next decade will see business move from group performance metrics (like financial results) to individual performance metrics such as Expected Profit. Sport provides an early glimpse into this future. If it goes unanswered, organizations keep judging individuals by intuition instead of data. This analysis is a test case. If individual data can predict team results as well as a market of informed bettors, that's evidence individual-level measurement is worth building, in sports and in business.

## Research question
Can player performance statistics from earlier FIFA 2026 World Cup matches, aggregated to the team level and excluding goals, predict which team advances past its next knockout match, and how do those predictions compare with the betting odds?

## Data
- **Match statistics:** FIFA's per-team statistics for all 104 matches (passes, shots, ball carries, line breaks, play under pressure, distance covered, and more), from [FIFA](https://www.fifa.com/en/tournaments/mens/worldcup/canadamexicousa2026/statistics). Team totals were checked against the individual player stats.
- **Results and odds:** who won, who advanced, and closing betting odds from [FOX Sports](https://www.foxsports.com/soccer/fifa-world-cup/stats), turned into win probabilities.
- One group game (Belgium–Egypt) was left out because FIFA's detailed stats were missing for it.

Files are in `data/`, used for non-commercial, educational purposes.

## How it works
- **No peeking ahead:** each team's form comes only from matches it had already played. The model learned from group games and was then tested on all 32 knockout games.
- **Fair comparisons:** stats are measured per 90 minutes, so games that went to extra time don't look better or worse just for being longer.
- **No goals:** goals were left out on purpose, to test whether the underlying play predicts results better than the headline number.
- **Models compared:** Lasso logistic regression (which also picks the most useful stats), K-nearest neighbors, a decision tree, and a support vector classifier, each tuned with cross-validation, against four simple baselines.

## Results (32 knockout games)

| Approach | Games called right | Accuracy |
|---|---|---|
| Coin flip | 16 | 50% |
| Team that scored more per game | 19 | 59% |
| Team with more group-stage points | 20 + 4 ties | 67% |
| Decision tree | 22 | 69% |
| **Lasso logistic regression (recommended)** | **23** | **72%** |
| K-nearest neighbors | 24 | 75% |
| Support vector classifier | 24 | 75% |
| Betting market | 24 | 75% |

![Knockout accuracy by model](images/model_comparison.png)

## Findings
In the end, the models can do about as well as the betting market. This makes sense as the betting market is using its own models, and future games always have elements that deviate from history. As John Madden said, "That's why the game is played."

- **Recommended model: Lasso logistic regression.** Two other models matched the betting market, but they can't explain their picks. Lasso is one game behind, within the noise for 32 games, and it shows what to look for.
- **Pressure is the signal.** Of 30 measures of play, Lasso kept three, all about pressure:
  - how often a team completes passes and other ball moves while being pressed
  - how often it moves the ball on while being pressed, per 90 minutes
  - how often it gets the ball past a line of defenders while being pressed
- **For managers:** these give something to watch and test before and during a game, to support them for their own team and hinder them for the opponent.
- **For business:** line breaks and distributions are analogous to handoffs and goal achievement, so the same approach can look at improving team performance.
- **Caveat:** the model learned from 36 games and was tested on 32. These are associations, not proof of cause.

![Stats the model kept](images/lasso_selected_features.png)

## Next steps
- Pull more match data to see if this works across global league play.
- Look at how these measures show up in an expected-goals model by player, starting lineup, and team.

## Repository
```
m24_Capstone.ipynb    analysis notebook (data checks, plots, features, models, results)
data/                 source CSVs
images/               saved figures
```
