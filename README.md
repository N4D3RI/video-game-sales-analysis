# Video Game Sales Analysis

Ice is a fictional online game retailer trying to decide where to put its 2017 advertising budget. This project works backwards from 16,715 game releases spanning 1980 to 2016 to answer the question they actually care about: what makes a game sell, and does the answer change depending on where you are selling it.

Short version of what came out of it: yes, quite a lot, and the regional differences are large enough that a single global ad strategy would waste money.

Completed as the Sprint 6 integrated case study in the TripleTen Data Science and ML program, reviewed and approved.

## The data

`games.csv`, 16,715 rows and 11 columns covering name, platform, release year, genre, sales in four regions, critic score, user score and ESRB rating.

Cleaning was mostly small stuff. Column names lowercased. `user_score` had "tbd" strings mixed in with the numbers, which I coerced to NaN so the column could be numeric. Release year kept as a nullable integer. Rows missing both name and genre dropped. Missing ESRB ratings labelled Unknown rather than dropped, since absence there is informative. Then a `total_sales` column summing the four regions.

The raw file is TripleTen course material so it is not redistributed here. The notebook reads it from `/datasets/games.csv`.

## Picking a window

This is the decision the whole analysis rests on, so it is worth being explicit about it.

Console generations turn over every six to eight years. Anything before 2013 is dominated by the PS2, Wii, PS3, X360 and DS era, and those platforms tell you nothing useful about 2017. So I cut the data to 2013 through 2016: 2,233 games. Recent enough to reflect the market heading into 2017, long enough to see a trend.

Everything in the platform, genre and regional sections below uses that window.

## What the numbers said

### Platforms

Total sales across 2013 to 2016:

| Platform | Total | Games | Median per game |
|---|---|---|---|
| PS4 | 314.14 | 392 | 0.20 |
| PS3 | 181.43 | 345 | 0.15 |
| XOne | 159.32 | 247 | 0.22 |
| 3DS | 143.25 | 303 | 0.09 |
| X360 | 136.80 | 186 | 0.27 |

PS4 leads on volume by a wide margin. The median column is there because totals alone reward platforms that simply have more titles, and it tells a slightly different story: X360 and XOne have the strongest typical game even though PS4 sells more overall.

### Do review scores predict sales

For PS4, Pearson correlation against total sales:

* critic score: 0.407
* user score: 0.032 negative

That gap is the finding. Critic score carries a real if moderate signal. User score carries essentially none. The pattern repeats across every major platform:

| | PS4 | PS3 | XOne | 3DS | X360 |
|---|---|---|---|---|---|
| Critic | 0.407 | 0.334 | 0.417 | 0.357 | 0.350 |
| User | 0.032 neg | 0.002 | 0.069 neg | 0.242 | 0.012 neg |

3DS is the one exception worth flagging, with user score at 0.242. Everywhere else it sits at zero.

### Regions do not agree

Top platforms by region:

| Rank | North America | Europe | Japan |
|---|---|---|---|
| 1 | PS4 (108.74) | PS4 (141.09) | 3DS (67.81) |
| 2 | XOne (93.12) | PS3 (67.81) | PS3 (23.35) |
| 3 | X360 (81.66) | XOne (51.59) | PSV (18.59) |

Top genres by region:

| Rank | North America | Europe | Japan |
|---|---|---|---|
| 1 | Action (126.05) | Action (118.13) | RPG (51.04) |
| 2 | Shooter (109.74) | Shooter (87.86) | Action (40.49) |
| 3 | Sports (65.27) | Sports (60.52) | Misc (9.20) |

North America and Europe look broadly similar. Japan looks like a different market entirely. Xbox One sold 0.25 in Japan against 21.63 in North America, and RPGs top the Japanese chart while sitting fourth in the West.

### Hypothesis tests

Two Welch t tests, alpha 0.05, run on the full 1980 to 2016 dataset rather than the 2013 to 2016 window.

Average user rating, Xbox One against PC:

* XOne n=182, mean 6.521. PC n=770, mean 7.062
* t = 4.653 negative, p < 0.0001
* Reject the null. The means differ.

Average user rating, Action against Sports:

* Action n=1830, mean 7.054. Sports n=1103, mean 6.961
* t = 1.577, p = 0.1148
* Fail to reject. No significant difference.

Welch rather than Student because the two groups have unequal variances and unequal sample sizes, and Welch does not assume otherwise.

## What I would tell Ice

Put the 2017 budget behind PS4 and Xbox One in North America and Europe, and behind 3DS in Japan. Weight toward Action and Shooter titles in the West and RPGs in Japan. Use critic scores as a signal when choosing which titles to push, and ignore user scores, because the data says they do not predict sales.

The regional split is the part I would push hardest. Treating Japan like a smaller version of North America would put money behind the wrong consoles and the wrong genres at the same time.

## One caveat worth stating

The two hypothesis tests run against the full dataset, not the 2013 to 2016 window used everywhere else in the analysis. That is worth knowing when reading them next to the rest: they describe user ratings across the whole history of the dataset, not the recent market the sales conclusions are drawn from. Rerunning them on the filtered frame would be the first thing I would change.

## Stack

Python 3, pandas, NumPy, Matplotlib, seaborn, SciPy for the statistics, Jupyter.

## Files

| File | Contents |
|---|---|
| `notebook.ipynb` | The full analysis, code, plots and conclusions |
| `requirements.txt` | Dependencies |

## Running it

```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```

The notebook expects the dataset at `/datasets/games.csv`. Change the `pd.read_csv(...)` call in the loading cell if yours lives elsewhere.
