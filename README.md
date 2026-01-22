# Refractive Vortex: Resolving the Hubble Tension

![Main Result](figures/banner_results.png)
*Figure 1: The hybrid decomposition showing the refractive shift (Panel A) and the residuals (Panel B).*


## Overview
This repository contains the codebase and data analysis pipeline for the paper **"Resolving the Hubble Tension via Refractive Lensing: A Cubic-Root Dispersion Law."**

We demonstrate that the Hubble Tension can be resolved by modeling the local Large Scale Structure (LSS) as a refractive medium with a frequency-dependent refractive index scaling as $\alpha = 1/3$. This model reconciles the local Supernova measurements (Pantheon+, SH0ES) with the CMB acoustic scale (Planck) without modifying the standard background expansion ($H_0 \approx 67.5$ km/s/Mpc).

## Repository Structure

```text
/
├── physics_model.py        # Core refractive engine (NFW potential, integration)
├── main_analysis.py        # Grid scans, likelihood minimization, and Monte Carlo
├── plot_hybrid_decomposition.py         # Generates the "Holy Trinity" Hubble Diagram
└── requirements.txt        # Python dependencies


## Reproducing paper figures

### Figure 1 (hybrid decomposition)

This repository includes `figure1_inputs.npz` which contains the precomputed arrays needed to reproduce Figure 1 exactly.

Run:

python code/plotting/plot_hybrid_decomposition.py --inputs figure1_inputs.npz

Outputs are written to `figures/`.

### Appendix Figure A1 (teardrop geometry)

Run:

python code/plotting/plot_teardrop_geometry.py --rs1 830 --rs2 2000

Outputs are written to `figures/`.

### Production MCMC statistics

See `production_run_stats.md` for the posterior summaries from the 12k production run.

## Data requirements (SN CSV)

This repository does **not** bundle Pantheon+ / SH0ES SN data.

To run the analysis, copy `data/sn_data_TEMPLATE.csv` to `data/sn_data.csv` and populate it with Pantheon+ (or equivalent) data. The analysis expects a CSV at `data/sn_data.csv` with the following columns:

- `z` (redshift)
- `mu` (distance modulus)
- `mu_err` (uncertainty on distance modulus)

A header-only template is provided at `data/sn_data_TEMPLATE.csv`.

### How to obtain the data

Download Pantheon+ (or an equivalent SN compilation you are licensed to use), then export or transform it into the required 3-column format. The analysis scripts assume **one row per SN**.

*If you use a different dataset, the figure and posterior numbers will not match the paper unless you replicate the exact selection and calibration used in the production run.*

## Repository layout

```
.
├── analysis/
│   └── main_analysis.py
├── code/
│   ├── physics_model.py
│   └── plotting/
│       ├── plot_hybrid_decomposition.py
│       └── plot_teardrop_geometry.py
├── data/
│   ├── figure1_inputs.npz
│   └── sn_data_TEMPLATE.csv
├── figures/
│   └── banner_results.png
├── production_run_stats.md
├── requirements.txt
├── .gitignore
└── README.md
```

