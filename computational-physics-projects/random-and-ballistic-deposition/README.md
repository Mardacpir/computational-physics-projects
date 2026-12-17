# Random Deposition and Ballistic Deposition

A lattice-based simulation comparing random deposition and a ballistic-deposition rule. The notebook tracks deposited-particle positions, visualizes the resulting surface configurations, and reports execution times.

## فارسی

مقایسهٔ شبیه‌سازی دو مدل لایه‌نشانی تصادفی و لایه‌نشانی بالستیک روی شبکه؛ جایگاه ذرات ذخیره، ساختار سطح نمایش و زمان اجرای هر مدل اندازه‌گیری می‌شود.

## Methods and implementation

- Random deposition: choose a column at random and place a particle in the first available cell in that column.
- Ballistic deposition: launch a particle in a randomly selected column; when the cell below is occupied, check neighboring diagonal positions according to the notebook’s implemented attachment rule.
- Visualize particle locations and report timing for each simulation.

## Repository structure

```text
random-and-ballistic-deposition/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── random_and_ballistic_deposition.ipynb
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

- The ballistic-deposition rule is documented as implemented in this notebook; it should not be assumed to cover every convention used in the literature.
- The original notebook notes that the equations associated with the models are not included. This repository documents the code behavior, not a full theoretical derivation.
- Random simulations produce different configurations between runs.

## Academic context

Coursework completed for *Foundations of Numerical Simulation*, Faculty of Physics, University of Tehran. The repository presents the computational work as coursework; it should not be interpreted as a peer-reviewed research result.

## Saved example figures

### Ballistic Deposition

![Ballistic Deposition](results/figures/ballistic_deposition.png)

### Random Deposition

![Random Deposition](results/figures/random_deposition.png)

