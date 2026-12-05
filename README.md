# How Much of a Correlation Does Gold Have With Winning Games?

Finding if a gold lead at 15 minutes accurately predicts a League of Legends win.

By: Grant Chen

## Introduction

League of Legends is a game that I personally hit Masters in, so I have quite a bit of experience with it. It's a 5v5 competitive game, and sometimes when I play, I feel like I get ahead early but still somehow manage to lose later from getting outscaled, especially in games against Nasus or other hard-scaling champions.

As a top laner, I feel this especially since I often have little impact on the rest of my team during the first 15 minutes. Because of this, I personally wanted to test how accurately a gold lead at 15 minutes predicts whether a team wins or loses.

The dataset comes from [Oracle's Elixir](https://oracleselixir.com/) and contains professional League of Legends match data from 2022. The original dataset contains 150,228 rows and 165 columns.

Some of the main columns I will be using are:

| Column | Description |
| --- | --- |
| gameid | An identifier for each game |
| side | Whether the team is on Blue or Red side, since there are differences between the two sides |
| result | 1 represents a win and 0 represents a loss |
| league | The league the match is played in, which could lead to differences in data collection |
| golddiffat15 | The difference in gold between the two teams at 15 minutes |
| killsat15 | The number of kills a team has at 15 minutes |
| xpdiffat15 | The difference in experience between the teams at 15 minutes |
| csdiffat15 | The difference in creep score between the teams at 15 minutes |

I will also be using some other statistics from 10 and 15 minutes later when building my prediction model. This is just from personal experience since a gold difference at 10 minutes could be lost by 15 minutes. By subtracting the differences at 10 minutes from 15 minutes, we can see if the team kept their momentum and is steadily growing their lead. 

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

The original dataset has both individual player stats and team stats. I really only care about the team stats since I'm looking at winning, which is a team effort, so I filtered out the individual player rows.

I also filtered for records marked as complete and removed rows with missing values in the columns used for my initial analysis. This left me with 21,262 team observations across 10,631 games.

These are the first five rows of my cleaned DataFrame.

| gameid | side | result | golddiffat15 |
| --- | --- | --- | ---: |
| ESPORTSTMNT01_2690210 | Blue | 0 | 107 |
| ESPORTSTMNT01_2690210 | Red | 1 | -107 |
| ESPORTSTMNT01_2690219 | Blue | 0 | -1763 |
| ESPORTSTMNT01_2690219 | Red | 1 | 1763 |
| ESPORTSTMNT01_2690227 | Blue | 1 | 1191 |

### Univariate Analysis

<iframe src="assets/gold.html" width="100%" height="450" frameborder="0"></iframe>

The distribution of gold difference at 15 minutes is roughly symmetric and centered around 0, which makes sense since one team's gold advantage is the other team's gold disadvantage.

<iframe src="assets/kills.html" width="100%" height="450" frameborder="0"></iframe>

The distribution of kills at 15 minutes is right-skewed, showing that most teams have relatively few kills. This could be because professional play tends to be slower and more coordinated compared to regular ranked games.

### Bivariate Analysis

<iframe src="assets/boxplot.html" width="100%" height="450" frameborder="0"></iframe>

Winning teams generally have a higher gold difference at 15 minutes, which makes sense if you think about it. However, we can still see some overlap between the two distributions, showing that having a gold lead doesn't always result in a win.

<iframe src="assets/gold_ranges.html" width="100%" height="450" frameborder="0"></iframe>

As the gold advantage increases, we can see that the win rate also increases. Teams that are ahead by more than 2,000 gold at 15 minutes win around 86% of their games, compared to around 14% for teams that are behind by 2,000 or more.

### Interesting Aggregates

| Gold Difference Range | Win Rate |
| --- | ---: |
| 2000+ Behind | 13.59% |
| 500-2000 Behind | 34.80% |
| 500- Behind | 45.47% |
| 500- Ahead | 54.45% |
| 500-2000 Ahead | 65.26% |
| 2000+ Ahead | 86.42% |

I chose 500 and 2,000 gold as my thresholds because, from my experience playing League of Legends, I feel like these numbers help separate small, decent, and really big gold differences at 15 minutes. Behind and ahead simply refer to whether a team has less or more gold than the opposing team. An exact gold difference of 0 is included in the 500- Behind group.

By grouping the data this way, we can see that a gold advantage is associated with a higher win rate, and the win rate continues to increase as the gold lead gets bigger. However, we can also see that teams with large gold deficits can still come back and win, and teams with large gold leads can still lose.

## Assessment of Missingness

### NMAR Analysis

I chose golddiffat15 as my missing column since it's probably the most important column we have, especially since gold plays a massive part in the game. I used the original uncleaned dataset since the cleaned dataset had the missing values removed. I also only used Blue side so that we wouldn't double count games. We can see that 1,888 games have missing gold difference stats, whereas 10,631 have them.

A possible explanation for NMAR is that an unusually large gold difference could be less likely to be recorded because of its magnitude. However, it's probably more related to how the leagues collect their data. Looking at the differences between leagues and getting more information about the way they record their data could help us see why the stats are missing and potentially explain the missingness as MAR.

### Missingness and League

- Null: The missingness of gold difference at 15 minutes does not depend on the league.
- Alternative: The missingness is different depending on the league.
- Test statistic: Total variation distance (TVD).
- Significance level: 0.05.

I did 1,000 permutations and saw that none of the simulated TVDs were as large as my observed TVD. I got an empirical p-value of 0, so I reject the null at a significance level of 0.05. Leagues may have different methods for collecting detailed statistics, which could explain this result.

### Missingness and Match Result

- Null: The missingness of gold difference is independent of whether the Blue side team wins or loses.
- Alternative: The missingness is different depending on whether the Blue side team wins or loses.
- Test statistic: Absolute difference in win rates.
- Significance level: 0.05.

<iframe src="assets/missingness.html" width="100%" height="450" frameborder="0"></iframe>

I again did 1,000 permutations and got a p-value of 0.279, so I fail to reject the null. This means that there isn't significant evidence that removing games with missing gold stats disproportionately removes Blue side wins or losses.

## Hypothesis Testing

- Null: Teams ahead in gold at 15 minutes have a 50% chance of winning.
- Alternative: Teams ahead in gold at 15 minutes have a greater than 50% chance of winning.
- Test statistic: Proportion of teams ahead in gold that end up winning.
- Significance level: 0.05.

I personally think 50% is an unreasonable win rate for teams ahead in gold, but I chose it since it's the midpoint for testing if a gold lead is associated with winning.

I used a binomial distribution and ran 1,000 simulations with a probability of 0.5.

<iframe src="assets/hypothesis.html" width="100%" height="450" frameborder="0"></iframe>

My observed win rate was 74.25%, and none of my simulations reached that win rate, giving me an empirical p-value of 0. I reject the null hypothesis.

We can see that there's strong evidence that teams ahead in gold at 15 minutes are more likely to win, but that doesn't guarantee it. Despite getting outscaled sometimes and losing from giving away a shutdown, an early gold advantage is nonetheless a very strong indicator of a win.

## Framing a Prediction Problem

After all that, I wanted to see how accurately I could actually predict if a team wins or loses using primarily stats at 15 minutes. This would be a binary classification problem since there are only two outcomes, so my response variable is result, where 1 is a win and 0 is a loss.

I chose accuracy as the evaluation metric since the dataset has an equal amount of wins and losses, and I want to predict both outcomes correctly instead of just one.

I'm only going to be using information at or before 15 minutes, since using things after that or information for the whole game in general wouldn't make sense since we wouldn't have that information when we make the prediction.

## Baseline Model

For the baseline model, I decided on a decision tree with a maximum depth of 3, using only two features:

- golddiffat15, which is the difference in gold between the two teams at 15 minutes.
- side, which means whether the team is on Blue or Red side.

I used one quantitative, one nominal, and no ordinal features. I used OneHotEncoder for side since Blue and Red are categorical values with no inherent order. I put the encoder and decision tree into one sklearn pipeline.

I split my data into 80% training and 20% testing based on gameid to prevent teams from the same game from ending up in both the training and testing data.

I found that the baseline model had an accuracy of 73.58%. This is honestly pretty good because a normal random guess would have an accuracy of around 50%, so with only two features, this is pretty good. I think I can get it higher though.

## Final Model

For the final model, I used logistic regression since I'm using many more variables, some of which I'm making on my own, and I'm trying to predict between two outcomes.

I wanted to use kills, assists, experience, CS, and many of the available statistics at 15 minutes, and even 10 minutes. My reasoning for using the 10-minute stats is to make momentum variables where I subtract the stats at 10 minutes from the stats at 15 minutes to see how much a team's lead changed between 10 and 15 minutes, which could help the model produce results more accurately.

I kept golddiffat15 and side from my baseline model and also included xpdiffat15 and csdiffat15.

The following are the variables I engineered myself:

| Feature | Description |
| --- | --- |
| gold_ratio | Team gold divided by the total gold of both teams at 15 minutes |
| kill_diff | Difference in kills between the two teams at 15 minutes |
| assist_diff | Difference in assists between the two teams at 15 minutes |
| gold_momentum | Gold difference at 15 minutes minus gold difference at 10 minutes |
| xp_momentum | XP difference at 15 minutes minus XP difference at 10 minutes |
| cs_momentum | CS difference at 15 minutes minus CS difference at 10 minutes |
| kill_momentum | Kill difference at 15 minutes minus kill difference at 10 minutes |
| total_kills | Total number of kills from both teams at 15 minutes |

I chose gold_ratio since the significance of a gold lead could change based on the total gold, which varies across games.

Kill_diff and assist_diff could give some more information about how fights are going, and total_kills lets me account for the fact that some games are just generally more aggressive.

I also made my own momentum features because I see so many games where we lose momentum early, so subtracting the 10-minute differences from the 15-minute differences just seems like a good idea to me. A team could be ahead at 15 minutes but slowly losing its lead, which we wouldn't be able to see from just the 15-minute stats.

### Hyperparameter Tuning

I used StandardScaler to standardize the numerical values like gold, kills, CS, and XP since they are on different scales, and OneHotEncoder for the side.

Using one sklearn pipeline and GridSearchCV, I tested different values of C, specifically 0.01, 0.1, 1, and 10. I wanted to find the best amount of regularization since C controls the strength of regularization in logistic regression, which can help prevent overfitting.

I used 5-fold cross-validation with GroupKFold so teams from the same game wouldn't be split between the training and validation data. I ended up with a best C value of 1.

### Model Performance

Finally, this is how my model did:

| Model | Accuracy |
| --- | ---: |
| Baseline Model (Decision Tree) | 73.58% |
| Final Model (Logistic Regression) | 74.61% |

My final model had an accuracy of 74.61%, which is an improvement of 1.03 percentage points over my baseline model. I used the same training and testing data for both models to compare them fairly.

I believe this improvement is good, though it isn't big at all, only being about one percentage point. My belief is that this is simply because kills, XP, and CS are already kind of related to gold difference, so the previous model, which used gold difference, already captured a lot of the information needed to predict the outcome.

## Fairness Analysis

For fairness, I wanted to see if my final model was better at predicting wins for different sides. There are differences between Blue and Red side, and some people even have a preference for Blue or Red side.

I chose recall since I wanted to see how often my model correctly predicted a win for teams that actually won on both sides.

- Group X: Blue side.
- Group Y: Red side.
- Null Hypothesis: The model has equal recall for both sides.
- Alternative Hypothesis: The model has different recall for both sides.
- Test Statistic: Absolute difference in recall.
- Significance Level: 0.05.

| Side | Recall |
| --- | ---: |
| Blue | 75.27% |
| Red | 73.87% |

We can see that Blue side has slightly higher recall, with a difference of around 1.40 percentage points.

I performed 1,000 permutations by shuffling the side labels of teams that actually won and recalculating the difference in recall using my final model's predictions.

<iframe src="assets/fairness.html" width="100%" height="450" frameborder="0"></iframe>

I got a p-value of 0.486, which is much bigger than 0.05, so I fail to reject the null hypothesis.

There's a slight difference in recall, but there isn't significant evidence that my model is better at predicting wins for one side than the other. This doesn't mean it's completely fair, but based on recall, it seems fairly balanced between the two sides.

## AI Acknowledgment

I used ChatGPT for some of the website formatting, coding assistance, a lot of debugging, going through the dataset to see what I could use, and brainstorming.
