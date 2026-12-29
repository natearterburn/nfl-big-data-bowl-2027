# Bend, Then Break

**NFL Big Data Bowl 2027 entry (University Track).** I measure edge-rusher *bend* in NFL game tracking and find the one moment of a Combine drill that previews it.

![Javon Solomon's Combine hoop drill beside a 2024 NFL rush, with his hoop exit turn and NFL corner highlighted together](writeup/figures/hero_solomon.gif)

**[Read the writeup](writeup/writeup.md)** · **[Run the notebook on Kaggle](https://www.kaggle.com/code/natearterburn/bend-then-break-combine-hoop-bend-to-nfl-corner)**

## The idea

Scouts prize *bend*: a tight arc around the tackle at speed, then flattening to the quarterback. It's rarely measured. This project measures it in two places:

- **Corner Rate** (NFL game tracking): how often an edge rusher turns the corner, how fast he goes through it, and how hard he accelerates out of it.
- **Hoop Exit Bend** (Combine tracking): lateral acceleration through the exit turn of the Run the Hoop drill, the one part of the drill that mirrors turning the corner.

## Key results

- Edge rushes with a corner end in pressure **18.6%** of the time, against **6.7%** without one (20,187 rushes, 2023-25).
- Corner Rate is a stable trait (split-half reliability **0.81**) and predicts **next season's** pressure rate (r = 0.49) at least as well as pressure rate itself.
- Within a player and at equal corner speed, accelerating harder out of the corner raises the chance of a pressure from 15.8% to 25.3% per SD, a test **specified before it was run**.
- The pre-specified Combine metric (bend averaged over all three hoop turns) points the right way but is **inconclusive**. Exploring further, the **exit turn** carries the signal: one SD better means an 8.7% NFL pressure rate against 7.6% for a prospect taken at the same draft slot (p < 0.001). Because that turn was found by looking at outcomes, it needs confirming on a new class.
- Day 3 and undrafted DL in the top quarter of Hoop Exit Bend beat their draft-slot expectation by **1.4 points** more than other late picks (95% CI 0.3 to 2.5), and most of them never ran a 3-cone.

The writeup reports the null and exploratory results as clearly as the strong ones.

## Repository

| File | What it is |
|---|---|
| `01_dl_bend.ipynb` | Full analysis: every number and figure in the writeup |
| `00_setup.ipynb` | Optional: converts the raw CSVs to parquet for faster local runs |
| `PRESPEC_corner_exit_accel.md` | Pre-specification of the corner exit-acceleration test, written before computing it |
| `writeup/writeup.md` | The competition writeup |
| `writeup/figures/` | Figures used in the writeup |
| `requirements.txt` | Python packages |

## Reproducing it

The data isn't included (competition rules). Download it from the [competition page](https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data) and put the CSV files in a `data/` folder in the project root.

```bash
python -m venv .venv
.venv\Scripts\activate        # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Then run `01_dl_bend.ipynb` top to bottom (about 6 minutes). It reads the raw CSVs directly, or the parquet files if you've run `00_setup.ipynb`. The easiest route is the [Kaggle version](https://www.kaggle.com/code/natearterburn/bend-then-break-combine-hoop-bend-to-nfl-corner), which runs with the data already attached.

## Methods and tools

Python (polars, pandas, statsmodels, matplotlib). Logistic models with player fixed effects for within-player in-game tests; GEE logistic models clustered by player, with random-intercept mixed-model checks, for Combine-to-NFL tests; empirical-Bayes shrinkage of player rates; leave-one-draft-class-out validation; a week-to-week beta-binomial projection; robustness across seven corner definitions; pre-specification of key tests.

## Author

Nate Arterburn, B.S. Data Science and Analytics, Case Western Reserve University (2027)
