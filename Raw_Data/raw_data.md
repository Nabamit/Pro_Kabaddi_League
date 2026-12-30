# Raw data

The raw files are not in this folder. This page gives the links and explains each file.

The data comes from the open source project [kabaddiPy](https://github.com/kabaddiPy/kabaddiPy) (licence: GPL-2.0). The two files that start with `pkl_` were built from its JSON files. The links go to the first version of this repo, so they always show the original data.

| File | Rows | Columns | Size |
|---|---|---|---|
| [pkl_matches_s1_s10.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/pkl_matches_s1_s10.csv) | 1,064 | 13 | 161 KB |
| [pkl_player_match_points.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/pkl_player_match_points.csv) | 13,737 | 8 | 817 KB |
| [PKL_AggregatedTeamStats.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/PKL_AggregatedTeamStats.csv) | 116 | 56 | 26 KB |
| [all_seasons_player_stats_rounded.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/all_seasons_player_stats_rounded.csv) | 1,636 | 43 | 271 KB |
| [AllSeasons_AllTeams_RaiderSuccessRate.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/AllSeasons_AllTeams_RaiderSuccessRate.csv) | 840 | 13 | 73 KB |
| [AllSeasons_AllTeams_DefenderSuccessRate.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/AllSeasons_AllTeams_DefenderSuccessRate.csv) | 988 | 18 | 81 KB |
| [ALL_Defensive_Skills_Merged.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/ALL_Defensive_Skills_Merged.csv) | 118 | 16 | 9 KB |
| [ALL_Raider_Skills_Merged.csv](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/ALL_Raider_Skills_Merged.csv) | 98 | 15 | 6 KB |

The script that built the two `pkl_` files is [here](https://github.com/Nabamit/Pro_Kabaddi_League/blob/fe0cfd9/scripts/build_matches.py).

**Extra source for checking:** the [official season tables](https://github.com/kabaddiPy/kabaddiPy/tree/10728eb1bb93f62b9a03bbada26200c51372fd47/pypi/kabaddiPy/PKL_Standings) (10 JSON files, one for each season). They have wins, losses, ties and points of each team. From Season 6 they also have the score of each match.

## pkl_matches_s1_s10.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/pkl_matches_s1_s10.csv) | 1,064 rows, 13 columns

One row for each match.

**First 5 rows**

| season | game_id | match_name | match_date | stage | venue | team_1 | score_1 | team_2 | score_2 | winner | margin | result_text |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Match 1 | 2014-07-26 | League | DOME,NSCI,SVP STADIUM,MUMBAI | U Mumba | 45 | Jaipur Pink Panthers | 31 | U Mumba | 14 | U Mumba beat Jaipur Pink Panthers (45 - 31) |
| 1 | 2 | Match 2 | 2014-07-26 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Dabang Delhi | 28 | Bengaluru Bulls | 47 | Bengaluru Bulls | 19 | Bengaluru Bulls beat Dabang Delhi (47 - 28) |
| 1 | 3 | Match 3 | 2014-07-27 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Bengaluru Bulls | 40 | Puneri Paltan | 37 | Bengaluru Bulls | 3 | Bengaluru Bulls beat Puneri Paltan (40 - 37) |
| 1 | 4 | Match 4 | 2014-07-27 | League | DOME,NSCI,SVP STADIUM,MUMBAI | U Mumba | 36 | Bengal Warriors | 25 | U Mumba | 11 | U Mumba beat Bengal Warriors (36 - 25) |
| 1 | 5 | Match 5 | 2014-07-28 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Puneri Paltan | 31 | Dabang Delhi | 35 | Dabang Delhi | 4 | Dabang Delhi beat Puneri Paltan (35 - 31) |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| game_id | ID of the match | 0 |
| match_name | Name of the match, for example Match 1 | 0 |
| match_date | Date of the match | 0 |
| stage | League, playoffs, semi final or final | 0 |
| venue | Name of the stadium (43 spellings) | 16 |
| team_1 | First team | 0 |
| score_1 | Points of the first team | 0 |
| team_2 | Second team | 0 |
| score_2 | Points of the second team | 0 |
| winner | Winning team, or Tie | 0 |
| margin | Difference between the scores | 0 |
| result_text | Result as a sentence | 27 |

## pkl_player_match_points.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/pkl_player_match_points.csv) | 13,737 rows, 8 columns

One row for each player in each match.

**First 5 rows**

| season | game_id | match_date | team | player_id | player_name | player_role | points |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2014-07-26 | U Mumba | 29 | Anup Kumar |  | 14 |
| 1 | 1 | 2014-07-26 | U Mumba | 146 | Surender Nada | Defender | 9 |
| 1 | 1 | 2014-07-26 | U Mumba | 105 | Shabeer Bappu |  | 8 |
| 1 | 1 | 2014-07-26 | U Mumba | 94 | Rishank Devadiga |  | 5 |
| 1 | 1 | 2014-07-26 | U Mumba | 54 | Jeeva Kumar |  | 3 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number | 0 |
| game_id | ID of the match | 0 |
| match_date | Date of the match | 0 |
| team | Team of the player | 0 |
| player_id | ID of the player | 0 |
| player_name | Name of the player | 0 |
| player_role | Raider, defender or all rounder | 4,771 |
| points | Points of the player in the match | 0 |

## PKL_AggregatedTeamStats.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/PKL_AggregatedTeamStats.csv) | 116 rows, 56 columns

One row for each team in each season, plus 12 rows for all seasons together (season = all). For most measures there is a rank, a total (`_value`) and a number per match (`_per-match`).

**First 5 rows (first 12 columns)**

| season | team_id | team_name | matches_played | team-average-raid-points_rank | team-avg-points-scored_rank | team-all-outs-conceded_rank | team-successful-tackle-percent_rank | team-super-raid_rank | team-raid_rank | team-successful-raid-percent_rank | team-dod-raid-points_rank |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Bengaluru Bulls | 16 | 8 | 6 | 7 |  | 7 |  |  | 5 |
| 1 | 2 | Dabang Delhi K.C. | 14 | 4 | 4 | 3 |  | 8 |  |  | 8 |
| 1 | 3 | Jaipur Pink Panthers | 16 | 3 | 1 | 6 |  | 5 |  |  | 1 |
| 1 | 4 | Bengal Warriors | 14 | 5 | 7 | 2 |  | 4 |  |  | 6 |
| 1 | 5 | U Mumba | 16 | 2 | 3 | 4 |  | 1 |  |  | 4 |

**Columns**

<details><summary>Show all 56 columns</summary>

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, or all | 0 |
| team_id | ID of the team | 0 |
| team_name | Team name | 0 |
| matches_played | Matches played | 0 |
| team-average-raid-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-avg-points-scored_rank | Rank for this measure (1 = first). Not used | 0 |
| team-all-outs-conceded_rank | Rank for this measure (1 = first). Not used | 0 |
| team-successful-tackle-percent_rank | Rank for this measure (1 = first). Not used | 68 |
| team-super-raid_rank | Rank for this measure (1 = first). Not used | 0 |
| team-raid_rank | Rank for this measure (1 = first). Not used | 68 |
| team-successful-raid-percent_rank | Rank for this measure (1 = first). Not used | 68 |
| team-dod-raid-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-super-tackles_rank | Rank for this measure (1 = first). Not used | 0 |
| team-raid-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-successful-raids_rank | Rank for this measure (1 = first). Not used | 0 |
| team-total-points-conceded_rank | Rank for this measure (1 = first). Not used | 0 |
| team-tackle-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-total-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-successful-tackles-per-match_rank | Rank for this measure (1 = first). Not used | 68 |
| team-all-outs-inflicted_rank | Rank for this measure (1 = first). Not used | 0 |
| team-average-tackle-points_rank | Rank for this measure (1 = first). Not used | 0 |
| team-successful-tackles_rank | Rank for this measure (1 = first). Not used | 0 |
| team-all-outs-conceded_value | All-outs conceded (the full team was out) | 0 |
| team-successful-tackle-percent_value | Successful tackles in % | 68 |
| team-super-raid_value | Super raids (3 or more points in one raid) | 0 |
| team-raid_value | Number of raids | 68 |
| team-successful-raid-percent_value | Successful raids in % | 68 |
| team-dod-raid-points_value | Points from do-or-die raids | 0 |
| team-super-tackles_value | Super tackles (3 or fewer defenders on the mat) | 0 |
| Total_touch_points_value | Touch points | 56 |
| Total_bonus_points_value | Bonus points | 56 |
| team-raid-points_value | Raid points | 0 |
| team-successful-raids_value | Successful raids | 0 |
| team-total-points-conceded_value | Points conceded | 0 |
| team-tackle-points_value | Tackle points | 0 |
| team-total-points_value | Points scored | 0 |
| team-successful-tackles_value | Successful tackles | 0 |
| team-successful-tackles-per-match_value | Successful tackles per match | 68 |
| team-all-outs-inflicted_value | All-outs made against the other team | 0 |
| team-average-raid-points_value | Raid points per match | 0 |
| team-avg-points-scored_value | Points scored per match | 0 |
| team-average-tackle-points_value | Tackle points per match | 0 |
| team-all-outs-conceded_per-match | All-outs conceded (the full team was out) (per match) | 0 |
| team-super-raid_per-match | Super raids (3 or more points in one raid) (per match) | 0 |
| team-raid_per-match | Number of raids (per match) | 0 |
| team-dod-raid-points_per-match | Points from do-or-die raids (per match) | 0 |
| team-super-tackles_per-match | Super tackles (3 or fewer defenders on the mat) (per match) | 0 |
| team-total-touch-points-ext_per-match | Touch points (per match) | 0 |
| team-total-bonus--points-ext_per-match | Bonus points (per match) | 0 |
| team-raid-points_per-match | Raid points (per match) | 0 |
| team-successful-raids_per-match | Successful raids (per match) | 0 |
| team-total-points-conceded_per-match | Points conceded (per match) | 0 |
| team-tackle-points_per-match | Tackle points (per match) | 0 |
| team-total-points_per-match | Points scored (per match) | 0 |
| team-all-outs-inflicted_per-match | All-outs made against the other team (per match) | 0 |
| team-successful-tackles_per-match | Successful tackles (per match) | 0 |

</details>

## all_seasons_player_stats_rounded.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/all_seasons_player_stats_rounded.csv) | 1,636 rows, 43 columns

One row for each player in each season. For most measures there is a rank, a total (`_value`) and a number per match (`_points_per_match`).

**First 5 rows (first 12 columns)**

| Unique_ID | season | player_id | player_id_clean | player_name | player_matches_played | player_position_id | player_position_name | player_team_name | team_id | team_full_name | player-super-tackles_rank |
|---|---|---|---|---|---|---|---|---|---|---|---|
| team_id_7\|Season3\|Simon Kibura | 3 | 10 | 10 | Simon Kibura | 2 | 8 | Raider | PUN | 7 | Puneri Paltan |  |
| team_id_4\|Season3\|Jang Kun Lee | 3 | 12 | 12 | Jang Kun Lee | 15 | 8 | Raider | KOL | 4 | Bengal Warriors | 18 |
| team_id_2\|Season3\|Seong Ryeol Kim | 3 | 13 | 13 | Seong Ryeol Kim | 8 | 9 | Defender | DEL | 2 | Dabang Delhi K.C. |  |
| team_id_6\|Season3\|Tae Deok Eom | 3 | 14 | 14 | Tae Deok Eom | 7 | 9 | Defender | PAT | 6 | Patna Pirates |  |
| team_id_7\|Season3\|Ajay Thakur | 3 | 26 | 26 | Ajay Thakur | 14 | 8 | Raider | PUN | 7 | Puneri Paltan |  |

**Columns**

<details><summary>Show all 43 columns</summary>

| Column | Meaning | Empty cells |
|---|---|---|
| Unique_ID | Team, season and player name | 0 |
| season | Season number | 0 |
| player_id | ID of the player | 2 |
| player_id_clean | ID of the player without empty cells | 0 |
| player_name | Name of the player | 0 |
| player_matches_played | Matches played | 0 |
| player_position_id | Code of the role | 0 |
| player_position_name | Raider, defender or all rounder | 56 |
| player_team_name | Short team name | 0 |
| team_id | ID of the team | 0 |
| team_full_name | Full team name | 0 |
| player-super-tackles_rank | Rank for this measure (1 = first). Not used | 893 |
| player-raid-points_rank | Rank for this measure (1 = first). Not used | 529 |
| player-super-raids_rank | Rank for this measure (1 = first). Not used | 1,199 |
| player-high-5s_rank | Rank for this measure (1 = first). Not used | 1,254 |
| player-tackle-points_rank | Rank for this measure (1 = first). Not used | 292 |
| player-avg-tackle-points_rank | Rank for this measure (1 = first). Not used | 292 |
| player-dod-raid-points_rank | Rank for this measure (1 = first). Not used | 880 |
| player-total-points_rank | Rank for this measure (1 = first). Not used | 0 |
| player-successful-tackles_rank | Rank for this measure (1 = first). Not used | 292 |
| player-successful-raids_rank | Rank for this measure (1 = first). Not used | 636 |
| super-10s_rank | Rank for this measure (1 = first). Not used | 1,346 |
| player-super-tackles_value | Super tackles | 893 |
| player-raid-points_value | Raid points | 529 |
| player-super-raids_value | Super raids | 1,199 |
| player-high-5s_value | High 5s (matches with 5 or more tackle points) | 1,254 |
| player-tackle-points_value | Tackle points | 292 |
| player-avg-tackle-points_value | Tackle points per match | 292 |
| player-dod-raid-points_value | Points from do-or-die raids | 880 |
| player-total-points_value | Total points | 0 |
| player-successful-tackles_value | Successful tackles | 292 |
| player-successful-raids_value | Successful raids | 636 |
| super-10s_value | Super 10s (matches with 10 or more raid points) | 1,346 |
| player-super-tackles_points_per_match | Super tackles (per match) | 893 |
| player-raid-points_points_per_match | Raid points (per match) | 529 |
| player-super-raids_points_per_match | Super raids (per match) | 1,199 |
| high-5s_points_per_match | High 5s (per match) | 1,254 |
| player-tackle-points_points_per_match | Tackle points (per match) | 292 |
| player-dod-raid-points_points_per_match | Points from do-or-die raids (per match) | 880 |
| player-total-points_points_per_match | Total points (per match) | 0 |
| player-successful-tackles_points_per_match | Successful tackles (per match) | 292 |
| player-successful-raids_points_per_match | Successful raids (per match) | 636 |
| super-10s_points_per_match | Super 10s (matches with 10 or more raid points) (per match) | 1,346 |

</details>

## AllSeasons_AllTeams_RaiderSuccessRate.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/AllSeasons_AllTeams_RaiderSuccessRate.csv) | 840 rows, 13 columns

One row for each raider in each season (Seasons 5 to 9).

**First 5 rows**

| Unique_ID | team_id | team | season | player-id | player-id-clean | Raider Name | Total Raids | Successful Raids | Raider Success Rate | Unnamed: 10 | Unnamed: 11 | Unnamed: 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| team_id_7\|Season5\|Deepak Hooda | 7 | Puneri Paltan | 5 | 41 | 41 | Deepak Hooda | 360 | 13200% | 37% |  | 1 | Bengaluru Bulls |
| team_id_7\|Season5\|Rajesh Mondal | 7 | Puneri Paltan | 5 | 85 | 85 | Rajesh Mondal | 269 | 7900% | 29% |  | 2 | Dabang Delhi |
| team_id_7\|Season5\|Sandeep Narwal | 7 | Puneri Paltan | 5 | 142 | 142 | Sandeep Narwal | 117 | 3000% | 26% |  | 3 | Jaipur Pink Panthers |
| team_id_7\|Season5\|Monu | 7 | Puneri Paltan | 5 | 3082 | 3082 | Monu | 77 | 1600% | 21% |  | 4 | Bengal Warriors |
| team_id_7\|Season5\|Rohit Kumar Choudary | 7 | Puneri Paltan | 5 | 217 | 217 | Rohit Kumar Choudary | 46 | 1000% | 22% |  | 5 | U Mumba |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| Unique_ID | Team, season and player name | 0 |
| team_id | ID of the team | 0 |
| team | Team name | 0 |
| season | Season number | 0 |
| player-id | ID of the player | 188 |
| player-id-clean | ID of the player. -1 = not known | 0 |
| Raider Name | Name of the raider | 0 |
| Total Raids | Number of raids | 0 |
| Successful Raids | Successful raids, written wrongly as %, for example 13200% = 132 | 0 |
| Raider Success Rate | Successful raids / total raids | 0 |
| Unnamed: 10 | Left-over spreadsheet column. Not used | 840 |
| Unnamed: 11 | Left-over spreadsheet column. Not used | 828 |
| Unnamed: 12 | Left-over spreadsheet column. Not used | 828 |

## AllSeasons_AllTeams_DefenderSuccessRate.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/AllSeasons_AllTeams_DefenderSuccessRate.csv) | 988 rows, 18 columns

One row for each defender in each season (Seasons 5 to 9).

**First 5 rows**

| Unique_ID | season | team_id | Team | player_id_copy_backup | Defender Name | Total Tackles | Successful Tackles | Defender Success rate | Unnamed: 9 | Unnamed: 10 | Unnamed: 11 | Unnamed: 12 | Unnamed: 13 | Unnamed: 14 | Unnamed: 15 | Unnamed: 16 | Unnamed: 17 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| team_id_4\|5\|Surjeet Singh | 5 | 4 | Bengal Warriors | 322 | Surjeet Singh | 142 | 72 | 51% |  | Maninder Singh | 143 |  |  |  |  | Bengaluru Bulls | 1 |
| team_id_4\|5\|Ran Singh | 5 | 4 | Bengal Warriors | 160 | Ran Singh | 103 | 49 | 48% |  | Jang Kun Lee | 12 |  |  |  |  | Dabang Delhi | 2 |
| team_id_4\|5\|Shrikant Tewthia | 5 | 4 | Bengal Warriors | 107 | Shrikant Tewthia | 91 | 31 | 34% |  | Deepak Narwal | 211 |  |  |  |  | Jaipur Pink Panthers | 3 |
| team_id_4\|5\|Vinod Kumar | 5 | 4 | Bengal Warriors | 387 | Vinod Kumar | 27 | 8 | 30% |  | Surjeet Singh | 322 |  |  |  |  | Bengal Warriors | 4 |
| team_id_4\|5\|Rahul Kumar | 5 | 4 | Bengal Warriors | 288 | Rahul Kumar | 25 | 6 | 24% |  | Ran Singh | 160 |  |  |  |  | U Mumba | 5 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| Unique_ID | Team, season and player name | 0 |
| season | Season number | 0 |
| team_id | ID of the team | 0 |
| Team | Team name | 0 |
| player_id_copy_backup | ID of the player | 224 |
| Defender Name | Name of the defender | 5 |
| Total Tackles | Number of tackles | 0 |
| Successful Tackles | Successful tackles | 0 |
| Defender Success rate | Successful tackles / total tackles | 0 |
| Unnamed: 9 | Left-over spreadsheet column. Not used | 988 |
| Unnamed: 10 | Left-over spreadsheet column. Not used | 790 |
| Unnamed: 11 | Left-over spreadsheet column. Not used | 790 |
| Unnamed: 12 | Left-over spreadsheet column. Not used | 963 |
| Unnamed: 13 | Left-over spreadsheet column. Not used | 988 |
| Unnamed: 14 | Left-over spreadsheet column. Not used | 988 |
| Unnamed: 15 | Left-over spreadsheet column. Not used | 988 |
| Unnamed: 16 | Left-over spreadsheet column. Not used | 976 |
| Unnamed: 17 | Left-over spreadsheet column. Not used | 964 |

## ALL_Defensive_Skills_Merged.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/ALL_Defensive_Skills_Merged.csv) | 118 rows, 16 columns

How many times each team used each tackle skill (Seasons 5 to 9). One column for each team.

**First 5 rows**

| Season | Tackle Type | Skill Type | Skill Name | Bengal Warriors (4) | Bengaluru Bulls (1) | Dabang Delhi (2) | Gujarat Giants (31) | Haryana Steelers (28) | Jaipur Pink Panthers (3) | Patna Pirates (6) | Puneri Paltan (7) | Tamil Thalaivas (29) | Telugu Titans (8) | U Mumba (5) | U.P. Yoddha (30) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | Successful Tackles | Defensive Skill | Ankle | 42 | 65 | 54 | 75 | 86 | 41 | 65 | 40 | 58 | 64 | 54 | 52 |
| 5 | Successful Tackles | Defensive Skill | Other | 47 | 37 | 33 | 51 | 40 | 33 | 42 | 41 | 40 | 47 | 39 | 45 |
| 5 | Successful Tackles | Defensive Skill | Push | 37 | 22 | 23 | 15 | 21 | 24 | 33 | 31 | 33 | 27 | 28 | 27 |
| 5 | Successful Tackles | Defensive Skill | Thigh | 10 | 18 | 14 | 19 | 12 | 5 | 17 | 14 | 7 | 18 | 11 | 20 |
| 5 | Successful Tackles | Defensive Skill | self out |  | 1 | 1 | 3 | 4 | 3 | 4 | 1 | 4 | 2 | 2 | 4 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| Season | Season number | 0 |
| Tackle Type | Successful or unsuccessful tackles | 0 |
| Skill Type | Group of the skill | 0 |
| Skill Name | Name of the skill, for example Ankle | 0 |
| Bengal Warriors (4) | Number of times for this team. The number in brackets is the team ID | 20 |
| Bengaluru Bulls (1) | Number of times for this team. The number in brackets is the team ID | 20 |
| Dabang Delhi (2) | Number of times for this team. The number in brackets is the team ID | 19 |
| Gujarat Giants (31) | Number of times for this team. The number in brackets is the team ID | 24 |
| Haryana Steelers (28) | Number of times for this team. The number in brackets is the team ID | 21 |
| Jaipur Pink Panthers (3) | Number of times for this team. The number in brackets is the team ID | 20 |
| Patna Pirates (6) | Number of times for this team. The number in brackets is the team ID | 21 |
| Puneri Paltan (7) | Number of times for this team. The number in brackets is the team ID | 10 |
| Tamil Thalaivas (29) | Number of times for this team. The number in brackets is the team ID | 11 |
| Telugu Titans (8) | Number of times for this team. The number in brackets is the team ID | 9 |
| U Mumba (5) | Number of times for this team. The number in brackets is the team ID | 16 |
| U.P. Yoddha (30) | Number of times for this team. The number in brackets is the team ID | 22 |

## ALL_Raider_Skills_Merged.csv

[Open the file](https://raw.githubusercontent.com/Nabamit/Pro_Kabaddi_League/fe0cfd9/data/ALL_Raider_Skills_Merged.csv) | 98 rows, 15 columns

How many times each team used each raid skill (Seasons 6 to 9). One column for each team.

**First 5 rows**

| Season | Skill Type | Skill Name | Bengal Warriors (4) | Bengaluru Bulls (1) | Dabang Delhi (2) | Gujarat Giants (31) | Haryana Steelers (28) | Jaipur Pink Panthers (3) | Patna Pirates (6) | Puneri Paltan (7) | Tamil Thalaivas (29) | Telugu Titans (8) | U Mumba (5) | U.P. Yoddha (30) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 6 | Counter Action Skill | Release | 104 | 86 | 99 | 118 | 75 | 97 | 97 | 48 | 49 | 64 | 109 | 96 |
| 6 | Counter Action Skill | Struggle | 25 | 27 | 18 | 27 | 25 | 17 | 21 | 21 | 17 | 14 | 36 | 25 |
| 6 | Counter Action Skill | Out Turn | 14 | 35 | 29 | 35 | 24 | 17 | 30 | 26 | 19 | 22 | 19 | 14 |
| 6 | Counter Action Skill | Jump | 9 | 19 | 14 | 12 | 8 | 3 | 6 | 13 | 17 | 5 | 8 | 7 |
| 6 | Counter Action Skill | In Turn | 6 | 7 | 10 | 2 | 7 | 2 | 6 | 5 | 9 | 5 | 6 | 7 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| Season | Season number | 0 |
| Skill Type | Group of the skill | 0 |
| Skill Name | Name of the skill, for example Release | 0 |
| Bengal Warriors (4) | Number of times for this team. The number in brackets is the team ID | 6 |
| Bengaluru Bulls (1) | Number of times for this team. The number in brackets is the team ID | 7 |
| Dabang Delhi (2) | Number of times for this team. The number in brackets is the team ID | 8 |
| Gujarat Giants (31) | Number of times for this team. The number in brackets is the team ID | 3 |
| Haryana Steelers (28) | Number of times for this team. The number in brackets is the team ID | 4 |
| Jaipur Pink Panthers (3) | Number of times for this team. The number in brackets is the team ID | 9 |
| Patna Pirates (6) | Number of times for this team. The number in brackets is the team ID | 8 |
| Puneri Paltan (7) | Number of times for this team. The number in brackets is the team ID | 7 |
| Tamil Thalaivas (29) | Number of times for this team. The number in brackets is the team ID | 7 |
| Telugu Titans (8) | Number of times for this team. The number in brackets is the team ID | 5 |
| U Mumba (5) | Number of times for this team. The number in brackets is the team ID | 4 |
| U.P. Yoddha (30) | Number of times for this team. The number in brackets is the team ID | 4 |
