# Bend, Then Break: The Combine Turn That Previews an NFL Edge Rusher's Corner

*NFL Big Data Bowl 2027 · Nate Arterburn*

![Animation: Javon Solomon's Combine hoop drill (left) beside a 2024 NFL rush (right). His hoop exit turn and his NFL corner, taken at 3.9 yd/s, are highlighted together; pressure follows 2.2 seconds after the snap.](figures/hero_solomon.gif)

In February 2024, Javon Solomon posted the highest exit-turn bend of the 109 prospects who ran the Combine's Run the Hoop drill. Teams took him 168th. As a rookie-contract edge rusher he pressured the quarterback on 11.4% of his pass rushes; of the 49 DL in this dataset with 200+ rushes, only three did better.

Scouts call this **bend**: a tight arc around the tackle at speed, then flattening to the quarterback. It's highly valued and rarely measured. This project measures it in two places:

- **Corner Rate** (NFL games): how often a rusher turns the corner, plus how fast he goes through it and how hard he accelerates out of it.
- **Hoop Exit Bend** (Combine): how hard a prospect bends through the one turn of the hoop drill that mirrors turning the corner.

The in-game measures are reliable and predict pressure. The Combine link is modest but **holds even after accounting for where a player was drafted**, it lives in one specific moment of the drill, and it's most useful on Day 3, where teams know least. I report both, including the test that came back empty.

## 1. Corner Rate: bend you can count on Sundays

Bend happens at one moment: **turning the corner**. Game tracking covers only this dataset's 510 prospects, so I measure it from the rusher's own path relative to the line of scrimmage ("inside" is known when he aligns outside a hash mark, since the ball is snapped between them).

> **A corner** is the first moment an edge rusher who was heading upfield (≤ 20°) within the last second flattens to **45° or more toward the quarterback**, 1-8 yards deep, at 2.5+ yd/s.

Corner Rate counts turns, not wins: the tackle isn't in the data. Across 20,187 edge rushes by these DL (2023-25 regular seasons), 15.5% produced a corner, and those rushes ended in pressure 18.6% of the time, against 6.7% for the rest.

![](figures/fig2_corner_rate.png)

Three things make Corner Rate useful:

- **It's a stable trait.** Split each player's rushes in half and the two Corner Rates agree with reliability 0.81.
- **It predicts production.** This season's Corner Rate correlates with **next season's** pressure rate at r = 0.49, at least as well as pressure rate itself does (0.43). Rushers who get the corner often also get more pressure on rushes where they don't (r = 0.37), so it isn't just counting its own wins.
- **How he takes the corner matters.** Comparing each rusher only with his own corners, 16.5% of corners lead to a pressure. Take the corner one standard deviation faster (roughly the gap between an average rep and one at the 84th percentile) and that rises to 22.0%. **Accelerating out of the corner** matters too: at equal corner speed, 15.8% to 25.3%, a test I specified before running it. Some of that is the win itself, since a rusher who has beaten the tackle can accelerate freely.

The Corner Rate leaders are producers:

| Corner Rate rank | Player | Pick | Corner Rate | Pressure rate* | Pressure rank |
|---|---|---|---|---|---|
| 1 | YaYa Diaby | 82 (2023) | 21.9% | 10.1% | 7 |
| 2 | Will McDonald | 15 (2023) | 19.9% | 9.8% | 8 |
| 3 | Austin Booker | 144 (2024) | 19.7% | 7.0% | 18 |
| 4 | Chop Robinson | 21 (2024) | 19.4% | 11.0% | 2 |
| 5 | Laiatu Latu | 15 (2024) | 19.0% | 9.3% | 11 |
| 6 | Jared Verse | 19 (2024) | 18.8% | 10.7% | 3 |

*\*Shrunk toward the average for sample size (average DL: 6.9%). Ranks among 33 edge rushers with 100+ edge rushes and 15+ corners.*

Five of the six rank in the top third for pressure; Booker hasn't converted his corners yet. The top quarter by Corner Rate averages a 9.3% pressure rate, against 6.2% for the bottom quarter. The notable exception: Will Anderson Jr., an All-Pro with the cohort's best pressure rate (12.1%), ranks 22nd because most of his pressure comes on rushes without a corner (9.9%, third-best of the 33).

## 2. Hoop Exit Bend: the Combine preview

Nearly every Run the Hoop attempt follows the same path: a first turn, a loop around the far hoop, an exit turn, then a sprint out (117 of 119 attempts). For each turn I measure lateral acceleration (speed × turning rate), the physical core of bend.

**The pre-specified metric.** Before testing it against NFL outcomes, I picked the metric on measurement quality alone. Lateral acceleration was the only measure consistent across the three turns, repeated across attempts (r = 0.79; only 10 players ran it twice), and tracks the 3-cone (r = -0.60). Averaged over all three turns, this **turn bend** points the right way but isn't conclusive: a prospect one SD above average pressures on 8.0% of NFL rushes, against 7.6% for an average prospect (95% CI 7.3-8.7%).

**Where the signal lives (exploratory).** Breaking the drill apart, the first turn and the loop show nothing (7.5% each). The **exit turn** does: one SD better means an 8.7% pressure rate, against 7.6% for a prospect **taken at the same draft slot** with the same weight, alignment, get-off and experience (95% CI 8.1-9.4%, p < 0.001; player-clustered model of 30,880 rushes by 90 DL). Over a full-time edge rusher's ~500-rush season, that's about 5 extra pressures. The effect points the same way in all three draft classes.

![](figures/fig3_hoop_turns.png)

The football logic is direct: the exit turn is the only part of the drill run while **accelerating out of a bend toward a target**, exactly what flattening to the quarterback asks for.

**Beyond the draft board, on a held-out class.** I fit a draft-day model (draft slot, weight, alignment) on two draft classes and predicted the third. Adding Hoop Exit Bend cut prediction error by 11.2% (6.1% for the pre-specified turn bend). The exit turn was chosen using all three classes, so this isn't a fully clean test.

**Does it show up on Sundays?** In how often a rusher gets the corner, yes; in how hard he finishes it, no. With all 80 edge rushers, one SD of Hoop Exit Bend takes Corner Rate from 15.7% to 17.0% (95% CI 15.9-18.2%). A pre-specified test of whether it predicts *acceleration out of the corner* found nothing (-0.01 yd/s per SD, CI -0.08 to +0.05).

![](figures/fig4_evidence.png)

## 3. How a team would use it

**In the draft: Day 3 and undrafted rushers.** The draft board is blurriest on Day 3, where a new data point is worth most. Of the 19 Day 3 picks and undrafted DL in the top quarter of Hoop Exit Bend, 14 never ran a 3-cone, leaving the hoop as the only agility read. The eight with 100+ NFL rushes **beat the pressure rate their draft slot, weight and alignment predicted** by 0.9 points on average (six of eight beat it), while other Day 3 and undrafted DL fell 0.5 points short: a 1.4-point gap (95% CI 0.3 to 2.5). It isn't a playing-time effect: high-bend late picks reached 100 rushes at the same rate (42% vs 44%), got no more snaps, and the gap holds counting every late pick who rushed at all (0.8 points, p = 0.03).

| Player | Pick | Pos | Exit Bend pctile | NFL rushes | Pressure rate* | vs. draft-slot expectation | Corner Rate |
|---|---|---|---|---|---|---|---|
| Javon Solomon | 168 (2024) | DE | 100 | 211 | 9.6% | +2.1 pts | 17.1% |
| Austin Booker | 144 (2024) | DE | 99 | 535 | 7.0% | -0.7 pts | 19.7% |
| Adetomiwa Adebawore | 110 (2023) | DT | 95 | 511 | 8.2% | +1.6 pts | interior |
| Cedric Johnson | 214 (2024) | DE | 93 | 216 | 10.3% | +3.3 pts | 18.4% |
| Jack Sawyer | 123 (2025) | OLB | 87 | 176 | 7.7% | +0.2 pts | 16.7% |

*\*Shrunk toward the average for sample size (average DL: 6.9%). Expectation model fit on all DL. None of the five ran a 3-cone. Exit bend is the exploratory metric, so this is a lead list, not proof.*

**In season: a week-to-week projection.** Early-season numbers are noisy: on held-out classes, going by a young rusher's rate so far is *worse* than assuming he's average for at least eight games. Instead, start from a preseason projection (draft slot, size, Hoop Exit Bend) and update it with each game's rushes using Bayesian shrinkage. With Hoop Exit Bend in the prior, it's the most accurate method at every point, 4-14% better than the average guess. The gain over a draft-and-size prior averages 7.8% (95% CI -3% to 15%): a working proof of concept.

![](figures/fig5_projection.png)

## 4. What this shows, and what it doesn't

- **Bend is measurable and matters in NFL games.** Corner Rate is stable, predicts next season's pressure, and holds up under six alternative corner definitions.
- **The Combine preview is modest and specific.** It's concentrated in the hoop's exit turn and shows up in how often rushers get the corner. The exit-turn result was found by looking at outcomes, so it needs confirming on a new class.
- **The biggest limit is sample size.** Only about 90 DL both ran the hoop and rushed in the NFL, so intervals are wide and some estimates, like the week-to-week gain, can't rule out zero.
- **Only players who reached the field can be scored.** 19 hoop prospects never rushed, mostly undrafted players with slightly below-average exit bend, so there's no sign of hidden high-bend busts.
- **What would confirm it:** the 2026 Combine class (a clean test of the exit turn), full 22-player tracking (the corner against the actual blocker), and repeated hoop attempts.

Coaches already teach it: *get the corner, keep your speed, finish to the quarterback.* Corner Rate, corner speed and corner exit acceleration measure each step weekly, and Hoop Exit Bend gives an early read on the first, for the prospects teams know least about.

---

## Appendix

**Methods.** Lateral acceleration = smoothed speed × turning rate (from successive `dir` values); tracking `a` is unsigned, so braking and turning are derived separately. Player pressure rates are empirical-Bayes shrunk. Combine tests use logistic GEE models clustered by player (robust SEs) on every rush; a random-intercept mixed model and player-level bootstrap and permutation tests agree. In-game tests use logits with player fixed effects. Odds ratios per SD: corner speed 1.43 (1.29-1.59), corner exit acceleration 1.80 (1.52-2.14), turn bend 1.05 (0.96-1.15), exit bend 1.15 (1.06-1.25), exit bend on Corner Rate 1.10 (1.01-1.19). Playing time doesn't drive the exit-bend result: weighting every player equally instead of every rush gives 1.18, and exit bend doesn't predict how many rushes a player gets once draft slot is known (p = 0.57). The week-to-week tool is beta-binomial updating from a regression prior fit on the other two classes.

**Robustness.** Under six alternative corner definitions (angle 40°/50°, depth 0.5-6/2-8 yd, speed 2.0/3.0 yd/s), corner speed odds ratios run 1.37-1.61 and Hoop Exit Bend → Corner Rate 1.09-1.12 (p < 0.05 in four of the six).

**What else was tried.** WR route-drill braking and turning didn't predict separation once body weight was controlled. Run the Hoop emerged from a screen of ~40 Combine tracking features, hence fixing the primary hoop metric on reliability first.

**Code.** All analysis, figures and the pre-specification: [public Kaggle notebook](https://www.kaggle.com/code/natearterburn/bend-then-break-combine-hoop-bend-to-nfl-corner).
