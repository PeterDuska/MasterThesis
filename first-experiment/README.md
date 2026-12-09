# Shared-transformer EV charging experiments

EV2Gym forecast scheduler and shared-transformer SAC pilot. The synthetic seminar demo is separate.

From the repository root, install the EV2Gym dependencies and, for SAC, PyTorch and Stable-Baselines3. The original pilot used the loader adjustment in `ev2gym-working-tree.patch`. Check whether it is already applied before applying it.

```sh
python first-experiment/simulate_forecast_control.py --output first-experiment/forecast-control-rerun
python first-experiment/verify_forecast_control.py first-experiment/forecast-control-rerun
python first-experiment/train_shared_sac.py --steps 3000 --output first-experiment/shared-sac-rerun
```

Use fresh output directories. Saved checkpoints, raw outputs and thesis documents are not included.
