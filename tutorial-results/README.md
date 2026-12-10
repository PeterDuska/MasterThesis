# EV2Gym tutorial run

This is the saved output of my introductory EV2Gym notebook. It is a simulator check, **not** a result from the shared-transformer thesis experiments.

## Setup

- Example: `ev2gym/example_config_files/V2GProfitPlusLoads.yaml` (workplace, 25 charging ports, solar and base load enabled).
- Controller: `ChargeAsFastAsPossible`.
- Seed: `42`. Step length: 15 minutes. The notebook stopped after the first 24 hours (96 of 112 configured steps), so these are partial-episode results.

## Saved output

| Metric | Value |
| --- | ---: |
| EVs spawned | 17 |
| Charging energy | 298.059 kWh |
| Discharging energy | 0 kWh |
| Cumulative simulator reward | -85,687.785 |

V2G was enabled in the example config, but the tutorial controller did not discharge. The reward is EV2Gym’s scenario-dependent score, not a monetary cost.

![Saved EV2Gym tutorial plot: charging power, electricity price, and connected ports](tutorial-plot.png)

[EV2Gym upstream repository and setup instructions](https://github.com/StavrosOrf/EV2Gym)
