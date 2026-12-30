# Analysis

The notebook [pkl_analysis.ipynb](pkl_analysis.ipynb) answers five questions with the clean files. It ran on Kaggle.

## Answers

| Question | Answer |
|---|---|
| 1. How have scoring, close games and ties changed? | Points went from 68.2 a match (Season 1) down to 59.1 (Season 4) and up to 72.0 (Season 10). Close games are 34.2% and ties are 9.8% |
| 2. Which teams are the best? | U Mumba 52.8% wins, Gujarat Giants 52.5%, Patna Pirates 52.5%. Tamil Thalaivas (29.1%) and Telugu Titans (29.2%) win the least |
| 3. Who are the top players? | Pardeep Narwal 1,699 points, Maninder Singh 1,442, Pawan Sehrawat 1,254. In defence Fazel Atrachali 486 tackle points |
| 4. Is there a home advantage? | No sign of one. 46.6% of decided home matches were won |
| 5. Raiding or tackling? | Tackling has the stronger link with winning |

## How to read the tests

- **H0** is the idea that nothing is happening.
- A small **p-value** (below 0.05) means the data does not fit H0 well.
- The **Holm p-value** is stricter. It protects against luck when many tests are done. The decision uses this number.
- The **effect size** says how big the pattern is.

## Tests

| # | Question | H0 | Test and why | p-value | Holm p | Effect size | Meaning |
|---|---|---|---|---|---|---|---|
| 1 | Did scoring change? | Same average in Seasons 1-4 and 5-10 | Welch t-test: compares two averages when the spread can be different | < 0.001 | < 0.001 | +6.53 points, d = 0.62 | Scoring went up |
| 2 | Do match points follow a normal curve? | Yes, they do | Shapiro-Wilk: a check for test 1 | < 0.001 | not used | skew = 0.44 | Not a perfect normal curve. Test 1 is still fine, because the groups are large |
| 3 | Did the share of ties change? | Same share in all seasons | Chi-square: compares shares in groups | 0.812 | 0.812 | V = 0.07 | No sign of a change |
| 4 | Do star teams win more or less? | Star share and win % are not related | Pearson correlation: two number columns | 0.249 | 0.700 | r = 0.11 | No clear link |
| 5 | Is there a home advantage? | Home teams win 50% of decided matches | Binomial test: a share against a fixed number | 0.233 | 0.700 | -3.4 percentage points | No sign of an advantage |
| 6 | Tackle points and win % | Not related | Pearson correlation | < 0.001 | < 0.001 | r = 0.50 | Clear link |
| 7 | Raid points and win % | Not related | Pearson correlation | 0.047 | 0.237 | r = 0.19 | Weak. Not clear after the correction |
| 8 | Tackle success % and win % | Not related | Pearson correlation | < 0.001 | < 0.001 | r = 0.67 | Strongest link |
| 9 | Raid success % and win % | Not related | Pearson correlation | 0.051 | 0.237 | r = 0.28 | Not clear |
| 10 | Points conceded and win % | Not related | Pearson correlation | < 0.001 | < 0.001 | r = -0.57 | Clear link: concede less, win more |
| 11 | Is the tackle link stronger than the raid link? | Both links are equal | Bootstrap: compares two links from the same teams | 0.012 | 0.070 | difference = 0.30 | Probably, but not proved |
| 12 | Do raid points, tackle points and all-outs together explain win %? | They explain nothing | Regression with F-test: many columns together | < 0.001 | < 0.001 | R² = 60.6% | Yes, they explain 60.6% of the differences |

## Good at one skill, or at both?

Strong = at or above the average of the same season.

| Group | Team-seasons | Average win % |
|---|---|---|
| Strong tackling, strong raiding | 17 | 55.4 |
| Strong tackling, weak raiding | 30 | 50.3 |
| Weak tackling, strong raiding | 31 | 45.1 |
| Weak tackling, weak raiding | 26 | 30.1 |

## Why some numbers differ from the first version of this repo

The first README had some expected numbers. They were made with the raw files. These results use the corrected data.

| Number | First README | Now | Why |
|---|---|---|---|
| Win % of U Mumba | 53.8 | 52.8 | 15 wrong U Mumba scores in Season 8 were corrected |
| Ties | 101 | 104 | 3 ties were written as wins |
| p-value of the tie test | 0.96 | 0.812 | The 3 corrected ties |
| Home matches decided, home win % | 335, 46.3 | 341, 46.6 | Clean city names and corrected scores |
| Points of Pardeep Narwal | 1,236 | 1,699 | The match file misses many players from Season 6. The season file is complete |
| Points of the two best scorers | 68% | 45.0% in a season, 57.5% in a match (Seasons 1-5) | The same missing players |
| Link of raid success % with win % | 0.29 | 0.28 | Corrected scores |
| p-value of the normal curve test | 0.002 | < 0.001 | We could get 0.002 only with Season 5 alone |

## Limits

- These are links. They do not prove the cause.
- Success % exists for only 48 team-seasons.
- The same 12 teams appear many times, so the rows are not fully independent.
- Season 8 had no home teams. It is not used for the home question.
