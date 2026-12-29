# Pre-specification: corner exit acceleration (written before any computation)
Written: 2026-12-20 ~21:35 CT, before computing the metric or looking at any result.

Motivation: the hoop drill's exit turn (bend while accelerating out of the turn) is the part that
predicts pressure (exploratory finding B2). The matching in-game motor task is accelerating out of the corner.

Metric: corner exit acceleration = smoothed speed at (t_c + 0.5 s) minus smoothed speed at t_c,
where t_c is the corner frame defined in Part A. Computed only on corner plays where the tracking
continues to t_c + 0.5 s and no pressure occurred before t_c + 0.5 s.

H1 (transfer, player level): hoop exit-turn bend (exit_lat, standardized) positively predicts corner exit
acceleration. Model: linear mixed model, exit_acc ~ exit_lat_z + weight + log draft pick + C(experience),
random intercept per player. Report coefficient, 95% CI, two-sided p. One test only.

H2 (game relevance, play level): within a player, higher corner exit acceleration predicts a pressure
occurring after t_c + 0.5 s. Model: logit with player fixed effects, controls c_speed (within-player),
c_depth, t_c, get-off. Report odds ratio per SD, 95% CI.

Secondary (not a test of H1): turn_bend_z in place of exit_lat_z, reported for completeness.
No other variants will be tried for H1/H2; if the results are null they are reported as null.
