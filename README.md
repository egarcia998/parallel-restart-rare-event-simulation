# Parallel & Restart Rare-Event Simulation

Simulation experiments for estimating rare-event probabilities (large deviations) by
splitting a fixed time budget across parallel independent particles, and by restarting
a process from a fixed distribution after it returns to a reference level.

Everything lives in a single notebook: [`parallel_and_restart_simulations.ipynb`](parallel_and_restart_simulations.ipynb).

## Contents

- **Parallel Lévy processes** — compound Poisson process with drift and Brownian
  motion, exponential jumps; barrier-hitting probability estimated by splitting a
  time budget across `N` independent particles.
- **Parallel random walks** — same particle-splitting idea applied to a simple
  biased random walk.
- **Estimator of π(K)** — M/M/1 queue occupancy probability at level `K`, compared
  between (a) an empirical mean occupation time / mean return time ratio and
  (b) direct Monte Carlo, against the closed-form M/M/1 stationary distribution.
- **Restarted Lévy process** — the same jump-diffusion as above, but restarted from
  a truncated-exponential distribution each time it returns to 0, with Wilson
  confidence intervals on the boundary-hitting probability.
- **Erlang loss system 2D** — a two-class loss network (independent per-class
  admission, joint capacity constraint), analyzed with the same particle-splitting
  framing as the Lévy process / random walk sections: the blocking probability is
  estimated for a single particle and rescaled by the particle count, across
  several total-capacity (large-deviations) levels.

## Setup

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `parallel_and_restart_simulations.ipynb` in Jupyter or VS Code and select
the `.venv` kernel.
