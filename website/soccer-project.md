---
layout: default
title: "Were the Champions Lucky? What 7,600 Shots Say About Tournament Football"
---

# Were the Champions Lucky? What 7,600 Shots Say About Tournament Football

*By Ahmed · CS-215 Final Project · December 2026*

Every major tournament ends with the same argument. Did the best team win, or did the champion just get lucky in front of goal? Do African, South American and European teams really play different kinds of football? Is everyone pressing higher than they used to?

I tested those arguments with data from six recent men's tournaments: the **2018 and 2022 World Cups, Euro 2020 and 2024, AFCON 2023 and Copa América 2024**. That's 314 matches, 7,622 shots and about 1.1 million recorded actions.

## The data

The data comes from [StatsBomb Open Data](https://github.com/statsbomb/open-data), a free release from a professional football analytics company. Analysts log every pass, shot, tackle and pressure along with where on the pitch it happened. For each shot they also record a **"freeze frame"**: where every visible player was standing at the moment the ball was struck.

## Step 1: Measuring how good a chance was

To decide whether a team was "lucky", I first needed to measure how good each chance was. Football analysts use **expected goals (xG)** for this: the probability that a shot becomes a goal, based on thousands of similar past shots. A tap-in from two yards might be worth 0.7 xG; a speculative shot from 30 yards might be worth 0.03.

I built my own xG model using **logistic regression**, a statistical method that turns a set of factors into a probability between 0 and 1. It looks at each shot's distance, its angle to the goal, whether it was a header, and, using the freeze frames, how many defenders were in the way and how much space the shooter had.

![Map of scoring probability across the penalty area, with every goal plotted](assets/soccer/xg_pitch_map.png)

The dark zone right in front of goal is where the model expects shots to go in; it fades fast as you move away. The orange dots are the 668 non-penalty goals from all six tournaments. Most of them come from a small area in the middle of the box.

![Which factors change the odds of scoring](assets/soccer/xg_odds_ratios.png)

**Distance matters most**, but **space matters almost as much**. Having more room to the nearest defender, or one fewer defender between the ball and the goal, raises the odds about as much as a better angle does. Headers are harder to score than shots with the foot from the same spot.

My model came close to StatsBomb's own professional model. On a standard accuracy score (AUC, where 0.5 is a coin flip), mine scored **0.78** and theirs **0.80**.

## Step 2: Were the champions lucky?

Adding up a team's xG across a tournament gives the number of goals its chances "deserved". Compare that with how many it actually scored, and you can see who finished well and who didn't.

![Each team's actual goals vs. expected goals at each tournament](assets/soccer/goals_vs_xg.png)

Teams above the dashed line scored more than expected; teams below it scored fewer. Finishing is noisy over 3 to 7 matches, so I **simulated each team's tournament 20,000 times**, treating every shot as a weighted coin flip with odds equal to its xG. That shows how often pure chance would produce a gap as big as the real one.

**The winners mostly weren't lucky.**
- **Côte d'Ivoire won AFCON 2023 while scoring slightly *fewer* goals than expected** (7 goals from 7.9 xG). For all the late drama of their run, they didn't win on lucky finishing.
- **Argentina won Copa América 2024 the same way** (9 goals from 10.4 xG).
- **Spain at Euro 2024** finished best of all the champions, but they also created more chances than any other team.

**The real outliers were elsewhere.** **Equatorial Guinea** scored 9 goals from 3.3 xG at AFCON 2023, which happened in fewer than 1 in 200 simulations. **France at Euro 2024** created 6.8 xG and scored a single non-penalty goal from a shot, a result chance produces only about 1% of the time.

Champions win by **creating a lot of chances**, not by finishing miraculously.

## Step 3: Do teams have distinct styles?

For every team at every tournament, I measured **how** it played: how much of the ball it had, how long and direct its passes were, and how high up the pitch it pressed opponents. Two techniques helped make sense of those measurements:
- **Principal component analysis (PCA)** compresses the seven measurements onto a two-dimensional map.
- **K-means clustering** groups teams whose styles are similar.

![152 tournament teams mapped by playing style](assets/soccer/style_clusters.png)

**Style is mostly one spectrum**, running from *keep the ball* (Spain, on the right) to *long and direct* (Iran, on the left). That one axis explains 70% of the differences between teams. The clusters split it into three groups: possession, balanced and direct.

Two things stood out:
- **No continent has a single "way of playing".** All six tournaments include teams of all three styles.
- **Style depends on the opponent.** Morocco moved from balanced (2018) to direct (2022, defending deep on their run to the World Cup semi-final) to possession (AFCON 2023, as favourites).

![Share of pressing done in the opponent's final third, by tournament](assets/soccer/press_trend.png)

**Teams press higher than they used to.** At the 2018 World Cup, 19% of pressures happened in the opponent's final third. By the 2022 World Cup and Euro 2024 that share was 24–25%.

## What I learned

- **Shot quality comes down to distance and space.** A simple model can get close to a professional one.
- **Champions win by creating chances, not by lucky finishing.**
- **Football styles form a spectrum, not continental boxes, and the press has moved up the pitch since 2018.**

**What I'd do next:** compare xG across providers. Hudl StatsBomb, Opta (Stats Perform), Wyscout, Understat and [American Soccer Analysis](https://www.americansocceranalysis.com/) all publish different xG numbers for the same shots, because they collect different inputs and train on different data. Seeing where they disagree would show how much a "lucky" verdict depends on whose model you trust.

## Behind the project

- **Full analysis and code:** [GitHub repository](https://github.com/tandiahm/soccer-tournaments-project) (the Colab notebook and data)
- **Data:** [StatsBomb Open Data](https://github.com/statsbomb/open-data) (Hudl StatsBomb)
- **Tools:** Python, pandas, scikit-learn, matplotlib, [mplsoccer](https://mplsoccer.readthedocs.io/)
