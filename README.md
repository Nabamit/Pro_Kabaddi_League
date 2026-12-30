# What Wins Kabaddi Matches?

Kabaddi has two main skills: **raiding** (attack) and **tackling** (defence). This project studies all 1,064 matches of the Pro Kabaddi League, Seasons 1 to 10, to find out **which skill goes together with winning**. It goes from raw data to a two-page report for managers.

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn, Plotly, Kaggle Notebooks, HTML and JavaScript

**Live dashboard:** [Open the interactive dashboard](https://nabamit.github.io/Pro_Kabaddi_League/Dashboard/dashboard.html)

**For managers:** [What wins Kabaddi matches (2 pages)](Report/What_Wins_Kabaddi_Matches.pdf)

## Main results

- **Defence goes together with winning more than attack does.** The link with win % is r = 0.67 for tackle success % and r = 0.28 for raid success %.
- **The best teams are good at both.** They win 55.4% of matches. Teams strong only at tackling win 50.3%. Teams strong only at raiding win 45.1%.
- **The game has more points now:** from 59.1 points a match in Season 4 to 72.0 in Season 10.
- **Matches are close:** 34.2% end with a margin of 3 points or fewer.
- **There is no sign of a home advantage.** Home teams won 46.6% of decided matches (p = 0.233).
- **The raw data had 19 wrong scores.** They are corrected here.

![Correlation of each measure with season win %](images/09_what_goes_with_winning.png)

## Questions

1. How have scoring, close games and ties changed over the seasons?
2. Which teams are the most successful, and which are the most consistent?
3. Who are the top players, and how much do teams depend on their stars?
4. Is there a home advantage?
5. Does raiding or tackling go together with winning?

## File structure

```
Pro_Kabaddi_League/
├── README.md                               Main page (you are here)
├── LICENSE                                 Licence file of this repo
├── Raw_Data/
│   └── raw_data.md                         Links to the raw data and what it contains
├── Clean_Data/
│   ├── clean_data.md                       What the clean files contain
│   ├── pkl_cleaning.ipynb                  Cleaning notebook
│   ├── matches_clean.csv                   One row for each match
│   ├── team_matches_clean.csv              One row for each team in each match
│   ├── team_seasons_clean.csv              One row for each team in each season
│   ├── player_seasons_clean.csv            One row for each player in each season
│   ├── player_matches_clean.csv            One row for each player in each match
│   ├── raiders_clean.csv                   Raids and success of each raider
│   ├── defenders_clean.csv                 Tackles and success of each defender
│   ├── skills_clean.csv                    Types of raid and tackle
│   ├── score_corrections.csv               The 19 corrected scores
│   └── cleaning_log.csv                    Every change that was made
├── Analysis/
│   ├── analyze_data.md                     Tests used and what they showed
│   └── pkl_analysis.ipynb                  Analysis notebook
├── Dashboard/
│   ├── dashboard.md                        What is in this folder and how to open it
│   ├── pkl_eda.ipynb                       Full story: cleaning log, EDA, tests, what wins
│   ├── dashboard.html                      Interactive dashboard
│   ├── dashboard_data.js                   Data used by the dashboard
│   ├── assets/                             Logos and drawings used by the dashboard
│   └── outputs/                            Every chart as PNG and HTML
├── Report/
│   ├── What_Wins_Kabaddi_Matches.pdf       Two-page report for managers
│   └── PKL_Full_Report.pdf                 Full report
└── images/                                 Charts used on this page
```

## Step by step

### Step 1. Get the raw data

**Where:** [Raw_Data/raw_data.md](Raw_Data/raw_data.md)

There are 8 CSV files about matches, teams and players. They come from the open source project [kabaddiPy](https://github.com/kabaddiPy/kabaddiPy).

### Step 2. Clean the data

**Where:** [Clean_Data/pkl_cleaning.ipynb](Clean_Data/pkl_cleaning.ipynb) | **Details:** [Clean_Data/clean_data.md](Clean_Data/clean_data.md)

| Problem | Found | What was done |
|---|---|---|
| Wrong scores | 19 matches | Used the official scores. 3 of them were ties written as wins |
| Team names | 14 names for 12 teams | One name for each team |
| Venue names | 43 spellings | Added one clean city column |
| Zeros that mean "not recorded" | 144 cells | Changed to missing |
| Repeated rows | 11 rows | Removed |
| Players missing from Season 6 | 5 players for each team, not 9 | Cannot be fixed. Marked, and not used for totals |

After cleaning, the wins, losses and ties of all 104 team-seasons agree with the official tables.

### Step 3. Analyse the data

**Where:** [Analysis/pkl_analysis.ipynb](Analysis/pkl_analysis.ipynb) | **Details:** [Analysis/analyze_data.md](Analysis/analyze_data.md)

The analysis looks at one column at a time, then two together, then three or more. There are 12 tests. Their p-values are corrected, because many tests were done.

### Step 4. Open the dashboard

**Where:** [Dashboard/dashboard.html](Dashboard/dashboard.html) | **Details:** [Dashboard/dashboard.md](Dashboard/dashboard.md)

The dashboard has four pages: Overview, Teams, Players and What wins. [Open it here](https://nabamit.github.io/Pro_Kabaddi_League/Dashboard/dashboard.html). The notebook [pkl_eda.ipynb](Dashboard/pkl_eda.ipynb) tells the full story and makes the data for the dashboard.

### Step 5. Read the reports

**Where:** [Report/What_Wins_Kabaddi_Matches.pdf](Report/What_Wins_Kabaddi_Matches.pdf) and [Report/PKL_Full_Report.pdf](Report/PKL_Full_Report.pdf)

The first PDF gives the answer in two pages. The second explains the full project.

## Results

| Question | Answer |
|---|---|
| 1. How has the game changed? | Scoring went up by 6.5 points a match (Seasons 5-10 against 1-4). Close games are 34.2% and ties are 9.8%. The share of ties did not clearly change (p = 0.812) |
| 2. Which teams are the best? | U Mumba (52.8% wins), Gujarat Giants (52.5%) and Patna Pirates (52.5%, and 3 titles). Haryana Steelers are the most consistent of the stronger teams |
| 3. Who are the stars? | Pardeep Narwal has the most points (1,699). Fazel Atrachali has the most tackle points (486). Two players make 45.0% of a team's points in a season, but star teams do not clearly win more or less |
| 4. Is there a home advantage? | No sign of one. 159 wins, 182 losses and 38 ties at home |
| 5. Raiding or tackling? | Tackling has the stronger link. It is probably more important, but this is not fully proved (p = 0.012, and 0.070 after the correction) |

### The game has more points now

![Average points in a match by season](images/02_scoring_by_season.png)

### No team stays at the top

![Heat map of win % by team and season](images/05_team_season_heatmap.png)

### The top players

![Top 10 players by points and by tackle points](images/06_top_players.png)

### Good at one skill, or at both?

![Average win % of four groups of teams](images/11_four_groups.png)

## Conclusion

Raiders get most of the points, but a strong defence goes together with more wins. A team that must choose should build its defence first. The best plan is to be good at both.

**What teams can do**
1. Keep part of the budget for good defenders.
2. Follow tackle success %, not only the number of tackles.
3. Practise close finishes, because one match in three is very close.

## Limits

- These are links. They do not prove the cause.
- Success % exists for only 48 of 104 team-seasons (Seasons 5, 8, 9 and 10).
- The same 12 teams appear many times, so the rows are not fully independent.
- The player-match file is not complete from Season 6.
- The scores of Seasons 1 to 5 were checked with the season tables, not match by match.

## How to run

1. Download this repo.
2. Install the packages:

   ```
   pip install pandas numpy scipy statsmodels matplotlib seaborn plotly kaleido jupyter
   ```

3. Run the notebooks in this order: `Clean_Data/pkl_cleaning.ipynb`, `Analysis/pkl_analysis.ipynb`, `Dashboard/pkl_eda.ipynb`. The first one needs the internet to load the raw data.
4. To see the dashboard, open `Dashboard/dashboard.html` in a browser. It needs no internet.

The cleaning and analysis notebooks ran on Kaggle. The story notebook `pkl_eda.ipynb` ran on a computer.

## Data source and licence

- **Data:** [kabaddiPy](https://github.com/kabaddiPy/kabaddiPy), licence GPL-2.0. It holds public data of the Pro Kabaddi League, Seasons 1 to 10 (2014 to 2024).
- **This repo:** see [LICENSE](LICENSE).
- **Logos and drawings:** they belong to the Pro Kabaddi League, its teams and their artists. The licence of this repo does not cover them.
- This is a study project. It is not connected with the Pro Kabaddi League.

## Author

**Nabamit Dutta** | [GitHub](https://github.com/Nabamit)
