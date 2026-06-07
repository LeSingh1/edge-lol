# LoL model card

- Task: binary classification, P(player goes over the line) for LoL props.
- Inputs: a player's recent game log for the stat, plus the line.
- Output: calibrated over/under probability.
- Training data: 198,555 synthesized (player, line, outcome) rows from real game logs.
- Held out test: 68,045 rows.
- Accuracy 82.9%, Brier 0.123, log loss 0.391 vs 0.393 baseline.
- Calibration: per stat isotonic regression, swing clamped to +/-0.20.
- Known limits: League of Legends. Basically no edge (0.6% lift) and the sample is thin at 198k. I keep it for completeness but I would not bet it. Esports lines are sharp.
- Status: deployed, healthy.
