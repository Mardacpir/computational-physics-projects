# Diffusion-Limited Aggregation (DLA)

A two-dimensional lattice simulation of diffusion-limited aggregation. A seed particle is fixed at the center; incoming particles perform nearest-neighbor random walks and attach when they become adjacent to the existing cluster.

## فارسی

شبیه‌سازی دوبعدی تجمع محدود به نفوذ روی شبکهٔ مربعی؛ ذرات با حرکت تصادفی نزدیک خوشه می‌شوند و پس از مجاورت به آن می‌چسبند. سپس رابطهٔ جرم–شعاع برای تخمین بعد فرکتالی بررسی می‌شود.

## Methods and implementation

- Square lattice with a central seed particle.
- Random walkers move along the four nearest-neighbor directions.
- Particles are launched near the current cluster radius and attach next to the cluster.
- The cluster is visualized and a mass–radius relation is fitted to estimate a fractal dimension.

## Repository structure

```text
diffusion-limited-aggregation/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── diffusion_limited_aggregation.ipynb
└── results/
    └── figures/
```

## Requirements

Python 3.10 or newer is recommended. Install the dependencies from this directory:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Launch Jupyter:

```bash
jupyter lab
```

Then open the notebook in `notebooks/` and run its cells from top to bottom. Some cells perform parameter sweeps and can take several minutes. Reduce the parameters near the top of the notebook for a quick test.

## Results and interpretation

The `results/figures/` folder contains figures saved in the original notebook outputs. Re-running the notebook may produce different results because the simulations use random numbers.

## Notes and limitations

- The fractal-dimension estimate depends on the selected scaling interval. The notebook currently fits all sampled radii whose enclosed mass exceeds 10; the original notes also point out that selecting the approximately linear region in the log–log plot is important.
- The simulation is stochastic, so a new run can produce a different cluster and estimate.

## Academic context

Coursework completed for *Foundations of Numerical Simulation*, Faculty of Physics, University of Tehran. The repository presents the computational work as coursework; it should not be interpreted as a peer-reviewed research result.

## Saved example figures

### Dla Cluster

![Dla Cluster](results/figures/dla_cluster.png)

### Dla Mass Radius Fit

![Dla Mass Radius Fit](results/figures/dla_mass_radius_fit.png)

