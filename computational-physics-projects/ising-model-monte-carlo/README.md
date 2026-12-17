# Two-Dimensional Ising Model: Monte Carlo Simulation

A Monte Carlo study of the square-lattice, two-dimensional Ising model using single-spin Metropolis updates. The notebook measures magnetization, susceptibility, specific heat, and the Binder cumulant, then explores finite-size scaling.

## فارسی

شبیه‌سازی مونت‌کارلو مدل ایزینگ دوبعدی با الگوریتم متروپولیس، برهم‌کنش نزدیک‌ترین همسایه و شرایط مرزی تناوبی؛ کمیت‌های مغناطش، پذیرفتاری، گرمای ویژه و کومولانت بایندر محاسبه و تحلیل مقیاس‌بندی اندازهٔ محدود بررسی می‌شود.

## Methods and implementation

- Random initial spin configurations on square lattices.
- Periodic boundary conditions and nearest-neighbor interactions.
- Single-spin Metropolis updates, with one Monte Carlo sweep consisting of L × L attempted updates.
- Thermalization followed by sampling of magnetization and energy.
- Temperature-dependent observables, Binder-cumulant crossing, finite-size scaling fits, and data-collapse plots.

## Repository structure

```text
ising-model-monte-carlo/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── ising_model_monte_carlo.ipynb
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

- The original notebook title incorrectly called this a percolation simulation; it has been corrected to match the actual Ising-model code.
- The original size list contained L = 8, 12, 16, while the finite-size analysis later accessed data for L = 24 and 32. The prepared notebook now uses L = 8, 12, 16, 24, 32 so those later cells have the data they reference.
- The full parameter sweep may take several minutes or longer, depending on hardware. For a quick test, reduce the lattice sizes, number of temperatures, and Monte Carlo steps.
- The code uses dimensionless units with k_B = 1 and J = 1 in the default setup.

## Academic context

Coursework completed for *Foundations of Numerical Simulation*, Faculty of Physics, University of Tehran. The repository presents the computational work as coursework; it should not be interpreted as a peer-reviewed research result.
