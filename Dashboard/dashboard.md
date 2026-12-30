# Dashboard

**Live dashboard:** [Open it here](https://nabamit.github.io/Pro_Kabaddi_League/Dashboard/dashboard.html)

## Files

| File | What it is |
|---|---|
| [pkl_eda.ipynb](pkl_eda.ipynb) | The full story: cleaning log, EDA, tests table and what wins. It also makes the dashboard data |
| [dashboard.html](dashboard.html) | The dashboard |
| [dashboard_data.js](dashboard_data.js) | The data of the dashboard, made by the notebook from the clean files |
| [outputs](outputs) | 11 charts, each as PNG and as interactive HTML |

## Pages

| Page | What it shows |
|---|---|
| Overview | Points by season, winning margins, cities and home results |
| Teams | Win % of each team, team and season heat map, attack and defence, champions |
| Players | Top 15 players, points by season and role, star share of each team |
| What wins | Links with win %, one measure in detail, four groups of teams, results of the tests |

## Slicers

| Slicer | Works on |
|---|---|
| Season (choose one or more) | All pages |
| Team | All pages |
| Stage, City | Overview and Teams. The other data has one row for a full season |
| Player role | Players |
| Measure | All pages. Each page has its own list |

**Clear all filters** goes back to the start.

## How to use it

- Click a bar, point or cell to filter the other charts. Click it again to undo.
- Point at a chart to see the exact numbers.
- Click **Table** to see the numbers of a chart as a table.
- On a phone, touch **Show filters** to open the slicers.

## How to open it on a computer

1. Download this repo.
2. Open `Dashboard/dashboard.html` in a browser. Keep `dashboard_data.js` in the same folder.

It needs no internet and no installation.

## Good to know

- Win % = wins / all matches. A tie is not a win.
- Home results use league matches in the home city. Season 8 had no home teams.
- The tests table is always for all seasons and all teams.
- With few rows, a correlation (r) can change a lot. Be careful when you filter to one team.
