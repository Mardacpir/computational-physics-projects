# Site Percolation on a Square Lattice

A numerical study of site percolation on a square lattice. Clusters are identified with the Hoshen–Kopelman labeling algorithm, and spanning probability and the largest-cluster fraction are examined across occupation probabilities and lattice sizes.

## فارسی

مطالعهٔ پرکولیشن جایگاهی روی شبکهٔ مربعی با الگوریتم برچسب‌گذاری هوشن–کوپلمن؛ احتمال خوشهٔ فراگیر و سهم بزرگ‌ترین خوشه در اندازه‌های مختلف شبکه و احتمال اشغال متفاوت بررسی می‌شود.

## Methods and implementation

- Generate random occupation configurations for a specified occupation probability p.
- Label connected clusters using the Hoshen–Kopelman algorithm and union-find style label merging.
- Measure vertical spanning probability and the fraction of sites belonging to the largest cluster.
- Fit finite-size trends to estimate nu and beta/nu.
- Visualize a representative cluster configuration near the square-lattice site-percolation threshold.

## Repository structure

```text
site-percolation-hoshen-kopelman/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── site_percolation_hoshen_kopelman.ipynb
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

- The original notebook used erf() in the fitting function but did not import it. The prepared notebook adds the required import from scipy.special, so that fitting section can run.
- The variable n_pinf was declared but not used; the current largest-cluster measurements use the same run count as the spanning-probability calculation (n_span).
- The run count and lattice sizes are computationally expensive; reduce n_span and L_list for a quick test.
- The reference threshold p_c = 0.592746 is used as a comparison marker in the plot.

## Academic context

Coursework completed for *Foundations of Numerical Simulation*, Faculty of Physics, University of Tehran. The repository presents the computational work as coursework; it should not be interpreted as a peer-reviewed research result.

## Saved example figures

### Percolation Configuration

![Percolation Configuration](results/figures/percolation_configuration.png)

### Percolation Scaling

![Percolation Scaling](results/figures/percolation_scaling.png)

