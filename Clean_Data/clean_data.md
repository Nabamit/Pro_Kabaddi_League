# Clean data

The clean files are made by the notebook [pkl_cleaning.ipynb](pkl_cleaning.ipynb). It ran on Kaggle.

| File | Rows | Columns | Size |
|---|---|---|---|
| [matches_clean.csv](matches_clean.csv) | 1,064 | 18 | 161 KB |
| [team_matches_clean.csv](team_matches_clean.csv) | 2,128 | 11 | 160 KB |
| [team_seasons_clean.csv](team_seasons_clean.csv) | 104 | 24 | 11 KB |
| [player_seasons_clean.csv](player_seasons_clean.csv) | 1,636 | 15 | 123 KB |
| [player_matches_clean.csv](player_matches_clean.csv) | 13,726 | 9 | 889 KB |
| [raiders_clean.csv](raiders_clean.csv) | 840 | 8 | 41 KB |
| [defenders_clean.csv](defenders_clean.csv) | 988 | 7 | 44 KB |
| [skills_clean.csv](skills_clean.csv) | 2,592 | 7 | 168 KB |
| [score_corrections.csv](score_corrections.csv) | 19 | 9 | 1 KB |
| [cleaning_log.csv](cleaning_log.csv) | 22 | 5 | 2 KB |

## What was cleaned

| Step | File | Problem | Fix | Rows or cells |
|---|---|---|---|---|
| 1 | matches | Two teams have two names each | One name for each team | 170 |
| 2 | matches | Score is not the official score | Use the official score | 19 |
| 3 | matches | Tie written as a win | Fixed by the correct score | 3 |
| 4 | matches | 43 venue spellings | Added a clean city column | 1048 |
| 5 | matches | No venue | Marked as Unknown | 16 |
| 6 | player_matches | Repeated rows (game 1768) | Dropped the copies | 11 |
| 7 | player_matches | Role is empty | Filled from the season file with player_id | 4539 |
| 8 | player_matches | Role is not in any file | Marked as Unknown | 410 |
| 9 | player_matches | Only about 5 players for each team are listed (Seasons 6-10) | Cannot be fixed. Marked with player_list_complete = False | 6982 |
| 10 | player_seasons | No player ID | Used the ID found in the other rows | 2 |
| 11 | player_seasons | Two players share one ID | Used the correct ID from the match file | 1 |
| 12 | player_seasons | Empty raid or tackle points | Set to 0, because raid + tackle = total | 821 |
| 13 | team_seasons | Rows with season = 'all' | Dropped | 12 |
| 14 | team_seasons | False zeros (not recorded) | Changed to missing | 144 |
| 15 | raiders | Player ID is -1 | Changed to missing | 188 |
| 16 | raiders | Successful raids written like 13200% | Changed to whole numbers | 840 |
| 17 | raiders | Other team spellings | One name for each team | 277 |
| 18 | raiders | Row is not a real player | Marked with is_named_player = False | 0 |
| 19 | defenders | Other team spellings | One name for each team | 84 |
| 20 | defenders | Row is not a real player | Marked with is_named_player = False | 6 |
| 21 | skills | Spelling mistake 'Tackes' | Corrected | 4 |
| 22 | skills | One column for each team | Changed to one row for each team | 2592 |

## Checks

| Check | Result |
|---|---|
| Matches before and after | 1,064 and 1,064 |
| Points of all teams | 71,214 before, 71,276 after. The difference (+62) comes only from the 19 corrected scores |
| Ties | 101 before, 104 after. Three ties were written as wins |
| Win, loss and tie numbers against the official tables | 4 of 104 team-seasons were wrong before. 0 are wrong now |
| Champions of the 10 seasons | All correct |
| Teams | 12 (14 names in the raw data) |

## What could not be fixed

- From Season 6, the player-match file lists only about 5 players for each team in a match. Before that it lists about 9.
- 16 matches have no venue. The city is Unknown.
- Success % exists for only 48 of 104 team-seasons (Seasons 5, 8, 9 and 10).
- One Season 3 match has 27 player points for 26 team points. The raw data does not show which number is wrong.

## matches_clean.csv

1,064 rows, 18 columns. One row for each match.

**First 5 rows**

| season | game_id | match_name | match_date | stage | venue | city | home_team | team_1 | score_1 | team_2 | score_2 | winner | margin | total_points | is_tie | tiebreak_winner | score_corrected |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Match 1 | 2014-07-26 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Mumbai | U Mumba | U Mumba | 45 | Jaipur Pink Panthers | 31 | U Mumba | 14 | 76 | False |  | False |
| 1 | 2 | Match 2 | 2014-07-26 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Mumbai |  | Dabang Delhi K.C. | 28 | Bengaluru Bulls | 47 | Bengaluru Bulls | 19 | 75 | False |  | False |
| 1 | 3 | Match 3 | 2014-07-27 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Mumbai |  | Bengaluru Bulls | 40 | Puneri Paltan | 37 | Bengaluru Bulls | 3 | 77 | False |  | False |
| 1 | 4 | Match 4 | 2014-07-27 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Mumbai | U Mumba | U Mumba | 36 | Bengal Warriors | 25 | U Mumba | 11 | 61 | False |  | False |
| 1 | 5 | Match 5 | 2014-07-28 | League | DOME,NSCI,SVP STADIUM,MUMBAI | Mumbai |  | Puneri Paltan | 31 | Dabang Delhi K.C. | 35 | Dabang Delhi K.C. | 4 | 66 | False |  | False |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| game_id | ID of the match | 0 |
| match_name | Name of the match | 0 |
| match_date | Date of the match | 0 |
| stage | League, Playoffs, Super Playoffs, Semi Final or Final | 0 |
| venue | Stadium name from the raw data, or Unknown | 0 |
| city | City of the match. Unknown = no venue in the raw data | 0 |
| home_team | Team that plays in its own city. None = no home team. Unknown = no venue | 663 |
| team_1 | First team | 0 |
| score_1 | Correct points of the first team | 0 |
| team_2 | Second team | 0 |
| score_2 | Correct points of the second team | 0 |
| winner | Winning team, or Tie | 0 |
| margin | Difference between the scores | 0 |
| total_points | Points of both teams together | 0 |
| is_tie | True if the scores are equal | 0 |
| tiebreak_winner | Team that went to the next round after a tie | 1,063 |
| score_corrected | True for the 19 matches with a corrected score | 0 |

## team_matches_clean.csv

2,128 rows, 11 columns. Two rows for each match, one for each team.

**First 5 rows**

| season | game_id | match_date | stage | city | team | opponent | points_for | points_against | result | is_home |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2014-07-26 | League | Mumbai | Jaipur Pink Panthers | U Mumba | 31 | 45 | L | False |
| 1 | 1 | 2014-07-26 | League | Mumbai | U Mumba | Jaipur Pink Panthers | 45 | 31 | W | True |
| 1 | 2 | 2014-07-26 | League | Mumbai | Bengaluru Bulls | Dabang Delhi K.C. | 47 | 28 | W | False |
| 1 | 2 | 2014-07-26 | League | Mumbai | Dabang Delhi K.C. | Bengaluru Bulls | 28 | 47 | L | False |
| 1 | 3 | 2014-07-27 | League | Mumbai | Bengaluru Bulls | Puneri Paltan | 40 | 37 | W | False |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| game_id | ID of the match | 0 |
| match_date | Date of the match | 0 |
| stage | League, Playoffs, Super Playoffs, Semi Final or Final | 0 |
| city | City of the match. Unknown = no venue in the raw data | 0 |
| team | Team name (one name for each team) | 0 |
| opponent | The other team | 0 |
| points_for | Points scored | 0 |
| points_against | Points conceded | 0 |
| result | W = win, L = loss, T = tie | 0 |
| is_home | True if the team plays in its own city | 0 |

## team_seasons_clean.csv

104 rows, 24 columns. One row for each team in each season. This file answers the question "what wins?".

**First 5 rows**

| season | team_id | team | raid_points_per_match | tackle_points_per_match | all_outs_inflicted_per_match | all_outs_conceded_per_match | super_raids_per_match | super_tackles_per_match | do_or_die_points_per_match | raids_per_match | touch_points_per_match | bonus_points_per_match | raid_success_pct | tackle_success_pct | matches | points_for | points_against | wins | losses | ties | win_pct | league_points | league_position |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Bengaluru Bulls | 18.188 | 10.188 | 2.5 | 1.875 | 0.438 | 0.625 | 2.438 |  |  |  |  |  | 16 | 524 | 499 | 8 | 7 | 1 | 50 | 47 | 3 |
| 1 | 2 | Dabang Delhi K.C. | 20.357 | 9.571 | 2.571 | 3.286 | 0.357 | 0.714 | 2.214 |  |  |  |  |  | 14 | 473 | 500 | 5 | 8 | 1 | 35.71 | 32 | 6 |
| 1 | 3 | Jaipur Pink Panthers | 21.5 | 10.625 | 3.625 | 1.875 | 0.563 | 0.75 | 3.125 |  |  |  |  |  | 16 | 609 | 478 | 12 | 3 | 1 | 75 | 54 | 1 |
| 1 | 4 | Bengal Warriors | 20.214 | 8.714 | 1.571 | 3.571 | 0.786 | 1.143 | 2.286 |  |  |  |  |  | 14 | 446 | 531 | 4 | 9 | 1 | 28.57 | 24 | 7 |
| 1 | 5 | U Mumba | 21.688 | 9.813 | 2.625 | 2.375 | 0.75 | 0.75 | 2.438 |  |  |  |  |  | 16 | 571 | 519 | 9 | 4 | 3 | 56.25 | 51 | 2 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| team_id | ID of the team | 0 |
| team | Team name (one name for each team) | 0 |
| raid_points_per_match | Raid points per match | 0 |
| tackle_points_per_match | Tackle points per match | 0 |
| all_outs_inflicted_per_match | Times the full other team was out, per match | 0 |
| all_outs_conceded_per_match | Times the full own team was out, per match | 0 |
| super_raids_per_match | Raids with 3 or more points, per match | 0 |
| super_tackles_per_match | Tackles with 3 or fewer defenders, per match | 0 |
| do_or_die_points_per_match | Points from do-or-die raids, per match | 0 |
| raids_per_match | Raids per match | 56 |
| touch_points_per_match | Touch points per match | 44 |
| bonus_points_per_match | Bonus points per match | 44 |
| raid_success_pct | Successful raids in % | 56 |
| tackle_success_pct | Successful tackles in % | 56 |
| matches | Matches played | 0 |
| points_for | Points scored in the season | 0 |
| points_against | Points conceded in the season | 0 |
| wins | Wins | 0 |
| losses | Losses | 0 |
| ties | Ties | 0 |
| win_pct | Wins / matches, in % | 0 |
| league_points | Points in the official league table | 0 |
| league_position | Place in the official table | 0 |

## player_seasons_clean.csv

1,636 rows, 15 columns. One row for each player in each season. Use it for all player totals.

**First 5 rows**

| season | player_id | player_name | player_role | team | matches_played | total_points | raid_points | tackle_points | super_10s | high_5s | super_raids | super_tackles | do_or_die_raid_points | display_name |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3 | 10 | Simon Kibura | Raider | Puneri Paltan | 2 | 2 | 2 | 0 |  |  |  |  | 1 | Simon Kibura |
| 3 | 12 | Jang Kun Lee | Raider | Bengal Warriors | 15 | 90 | 79 | 11 | 2 |  | 2 | 2 | 33 | Jang Kun Lee |
| 3 | 13 | Seong Ryeol Kim | Defender | Dabang Delhi K.C. | 8 | 5 | 3 | 2 |  |  |  |  | 2 | Seong Ryeol Kim |
| 3 | 14 | Tae Deok Eom | Defender | Patna Pirates | 7 | 1 | 1 | 0 |  |  |  |  |  | Tae Deok Eom |
| 3 | 26 | Ajay Thakur | Raider | Puneri Paltan | 14 | 56 | 52 | 4 | 1 |  | 2 |  | 23 | Ajay Thakur |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| player_id | ID of the player. Use this to join, because some names are shared | 0 |
| player_name | Name of the player | 0 |
| player_role | Raider, Defender, All Rounder or Unknown | 0 |
| team | Team name (one name for each team) | 0 |
| matches_played | Matches played | 0 |
| total_points | Raid points + tackle points | 0 |
| raid_points | Raid points | 0 |
| tackle_points | Tackle points | 0 |
| super_10s | Matches with 10 or more raid points. Empty = not in the raw list | 1,346 |
| high_5s | Matches with 5 or more tackle points. Empty = not in the raw list | 1,254 |
| super_raids | Raids with 3 or more points | 1,199 |
| super_tackles | Tackles with 3 or fewer defenders | 893 |
| do_or_die_raid_points | Points from do-or-die raids | 880 |
| display_name | One name for each player ID, for charts | 0 |

## player_matches_clean.csv

13,726 rows, 9 columns. One row for each player in each match. **From Season 6 many players are missing.** Use only the rows with player_list_complete = True for totals.

**First 5 rows**

| season | game_id | match_date | team | player_id | player_name | player_role | points | player_list_complete |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2014-07-26 | U Mumba | 29 | Anup Kumar | Raider | 14 | True |
| 1 | 1 | 2014-07-26 | U Mumba | 146 | Surender Nada | Defender | 9 | True |
| 1 | 1 | 2014-07-26 | U Mumba | 105 | Shabeer Bappu | Raider | 8 | True |
| 1 | 1 | 2014-07-26 | U Mumba | 94 | Rishank Devadiga | Raider | 5 | True |
| 1 | 1 | 2014-07-26 | U Mumba | 54 | Jeeva Kumar | Defender | 3 | True |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| game_id | ID of the match | 0 |
| match_date | Date of the match | 0 |
| team | Team name (one name for each team) | 0 |
| player_id | ID of the player. Use this to join, because some names are shared | 0 |
| player_name | Name of the player | 0 |
| player_role | Raider, Defender, All Rounder or Unknown | 0 |
| points | Points of the player in the match | 0 |
| player_list_complete | True for Seasons 1 to 5, False for Seasons 6 to 10 | 0 |

## raiders_clean.csv

840 rows, 8 columns. One row for each raider in each season (Seasons 5 to 9).

**First 5 rows**

| season | team | player_id | player_name | total_raids | successful_raids | success_pct | is_named_player |
|---|---|---|---|---|---|---|---|
| 5 | Puneri Paltan | 41 | Deepak Hooda | 360 | 132 | 36.67 | True |
| 5 | Puneri Paltan | 85 | Rajesh Mondal | 269 | 79 | 29.37 | True |
| 5 | Puneri Paltan | 142 | Sandeep Narwal | 117 | 30 | 25.64 | True |
| 5 | Puneri Paltan | 3082 | Monu | 77 | 16 | 20.78 | True |
| 5 | Puneri Paltan | 217 | Rohit Kumar Choudary | 46 | 10 | 21.74 | True |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| team | Team name (one name for each team) | 0 |
| player_id | ID of the player. Use this to join, because some names are shared | 188 |
| player_name | Name of the player | 0 |
| total_raids | Number of raids | 0 |
| successful_raids | Successful raids | 0 |
| success_pct | Successful / total, in % | 0 |
| is_named_player | False = the raw data has no player name in this row | 0 |

## defenders_clean.csv

988 rows, 7 columns. One row for each defender in each season (Seasons 5 to 9).

**First 5 rows**

| season | team | player_name | total_tackles | successful_tackles | success_pct | is_named_player |
|---|---|---|---|---|---|---|
| 5 | Bengal Warriors | Surjeet Singh | 142 | 72 | 50.7 | True |
| 5 | Bengal Warriors | Ran Singh | 103 | 49 | 47.57 | True |
| 5 | Bengal Warriors | Shrikant Tewthia | 91 | 31 | 34.07 | True |
| 5 | Bengal Warriors | Vinod Kumar | 27 | 8 | 29.63 | True |
| 5 | Bengal Warriors | Rahul Kumar | 25 | 6 | 24 | True |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| team | Team name (one name for each team) | 0 |
| player_name | Name of the player | 0 |
| total_tackles | Number of tackles | 0 |
| successful_tackles | Successful tackles | 0 |
| success_pct | Successful / total, in % | 0 |
| is_named_player | False = the raw data has no player name in this row | 0 |

## skills_clean.csv

2,592 rows, 7 columns. How many times a team used a skill in a season (Seasons 5 to 9).

**First 5 rows**

| season | team | skill_group | outcome | skill_type | skill_name | count |
|---|---|---|---|---|---|---|
| 5 | Bengal Warriors | Tackle | Successful | Defensive Skill | Ankle | 42 |
| 5 | Bengal Warriors | Tackle | Successful | Defensive Skill | Other | 47 |
| 5 | Bengal Warriors | Tackle | Successful | Defensive Skill | Push | 37 |
| 5 | Bengal Warriors | Tackle | Successful | Defensive Skill | Thigh | 10 |
| 5 | Bengal Warriors | Tackle | Successful | Defensive Skill | self out |  |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| team | Team name (one name for each team) | 0 |
| skill_group | Raid or tackle skill | 0 |
| outcome | Successful or unsuccessful | 0 |
| skill_type | Group of the skill | 0 |
| skill_name | Name of the skill | 0 |
| count | Number of times. Empty = not in the raw data | 285 |

## score_corrections.csv

19 rows, 9 columns. The 19 matches with a wrong score in the raw data.

**First 5 rows**

| season | game_id | match_date | team_1 | score_1 | official_score_1 | team_2 | score_2 | official_score_2 |
|---|---|---|---|---|---|---|---|---|
| 6 | 641 | 2018-10-14 | Haryana Steelers | 28 | 27 | Puneri Paltan | 45 | 45 |
| 6 | 667 | 2018-10-31 | Patna Pirates | 42 | 41 | Bengaluru Bulls | 43 | 43 |
| 6 | 669 | 2018-11-02 | U.P. Yoddha | 25 | 24 | Tamil Thalaivas | 47 | 46 |
| 6 | 723 | 2018-12-06 | Dabang Delhi K.C. | 38 | 37 | Tamil Thalaivas | 33 | 33 |
| 8 | 2706 | 2021-12-24 | U Mumba | 22 | 27 | Dabang Delhi K.C. | 31 | 31 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| season | Season number, 1 to 10 | 0 |
| game_id | ID of the match | 0 |
| match_date | Date of the match | 0 |
| team_1 | First team | 0 |
| score_1 | Raw score of the first team | 0 |
| official_score_1 | Official score of the first team | 0 |
| team_2 | Second team | 0 |
| score_2 | Raw score of the second team | 0 |
| official_score_2 | Official score of the second team | 0 |

## cleaning_log.csv

22 rows, 5 columns. Every change that was made.

**First 5 rows**

| step | file | problem | fix | rows_or_cells |
|---|---|---|---|---|
| 1 | matches | Two teams have two names each | One name for each team | 170 |
| 2 | matches | Score is not the official score | Use the official score | 19 |
| 3 | matches | Tie written as a win | Fixed by the correct score | 3 |
| 4 | matches | 43 venue spellings | Added a clean city column | 1048 |
| 5 | matches | No venue | Marked as Unknown | 16 |

**Columns**

| Column | Meaning | Empty cells |
|---|---|---|
| step | Number of the step | 0 |
| file | File that was changed | 0 |
| problem | What was wrong | 0 |
| fix | What was done | 0 |
| rows_or_cells | How many rows or cells | 0 |
