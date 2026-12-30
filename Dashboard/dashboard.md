# Dashboard

**Live dashboard:** [Open it here](https://nabamit.github.io/Pro_Kabaddi_League/Dashboard/dashboard.html)

## Files

| File | What it is |
|---|---|
| [pkl_eda.ipynb](pkl_eda.ipynb) | The full story: cleaning log, EDA, tests table and what wins. It also makes the dashboard data |
| [dashboard.html](dashboard.html) | The dashboard |
| [dashboard_data.js](dashboard_data.js) | The data of the dashboard, made by the notebook from the clean files |
| [assets](assets) | The pictures of the theme: Pro Kabaddi logo, 12 team logos and four drawings |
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
| Team (list or team logos) | All pages |
| Stage, City | Overview and Teams. The other data has one row for a full season |
| Player role | Players |
| Measure | All pages. Each page has its own list |

**Clear all filters** goes back to the start.

## How to use it

- Click a bar, point or cell to filter the other charts. Click it again to undo.
- Click a team logo to see one team. Its logo then shows faintly over the charts.
- Point at a chart to see the exact numbers.
- Click **Table** to see the numbers of a chart as a table.
- On a phone, touch **Show filters** to open the slicers.

## How to open it on a computer

1. Download this repo.
2. Open `Dashboard/dashboard.html` in a browser. Keep `dashboard_data.js` and the `assets` folder next to it.

It needs no internet and no installation.

## Theme

The colours are the official colours of [prokabaddi.com](https://www.prokabaddi.com).

| Colour | Used for |
|---|---|
| Purple `#16001e` `#25012f` `#38083e` `#4c0756` `#63096f` `#80198a` | Page, panel, cards and buttons |
| Orange `#ec6e13` `#ffa634` `#e94837` | The data and the active button |
| Lilac `#dbb4e0` | Small text |
| Orchid `#b85fc6` and grey `#9494ab` | Only the chart with three groups (Defence, Attack, Result) |
| Teal, green, yellow | Only the moving lines and bands, like in the drawings |

Orchid is the one data colour that is not on the site. It was added so that people with colour blindness can tell it from orange.

- Every page has its own drawing. No drawing is used twice.
- The bars grow, the lines are drawn and the numbers count up. **Pause motion** stops all animation. It is also off when your computer asks for less motion.

The logos and drawings belong to the Pro Kabaddi League, its teams and their artists. They are used here only for a study project. The licence of this repo does not cover them.

## Good to know

- Win % = wins / all matches. A tie is not a win.
- Home results use league matches in the home city. Season 8 had no home teams.
- The tests table is always for all seasons and all teams.
- With few rows, a correlation (r) can change a lot. Be careful when you filter to one team.
