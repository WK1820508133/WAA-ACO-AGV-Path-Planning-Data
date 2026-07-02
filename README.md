# WAA-ACO AGV Path Planning Data and MATLAB Code

This repository contains the simulation data, MATLAB code, statistical outputs, and publication figures associated with the manuscript:

**Operations-Management-Oriented AGV Path Planning in Structured Warehouses via Warehouse-Aisle-Aware Ant Colony Optimization**

Manuscript ID: `Access-2026-30116`

## Repository Contents

- `code/`
  - MATLAB simulation and figure-generation scripts.
  - `run_ieee_access_supplement_experiment.m` is the main experiment script.
  - `run_reproduce_quick.m` runs a lightweight verification experiment.
  - `run_full_experiment.m` reruns the formal 30-run benchmark and ablation experiments.
  - `make_publication_figures.m` redraws the final publication-style figures from saved results.

- `data/benchmark_30_runs/`
  - Formal benchmark results for Dijkstra, A*, ACO, IACO, RG-ACO, RRTS-ACO, and WAA-ACO on six structured warehouse maps.

- `data/ablation_30_runs/`
  - Formal ablation results for ACO, WAA-P, WAA-PH, and WAA-ACO.

- `figures/`
  - Final figure assets used for the manuscript.

- `docs/`
  - Additional repository and upload notes.

## Data Files

Each formal experiment folder contains:

- `formal_raw_results.csv`: per-run raw metrics.
- `formal_summary.csv`: map-level and algorithm-level summary statistics.
- `formal_stat_tests.csv`: Mann-Whitney U tests, Benjamini-Hochberg correction, and Cliff's delta effect-size results.
- `formal_results.mat`: MATLAB data containing maps, best paths, histories, parameters, and metrics.
- `README_formal.txt`: brief run summary generated with the experiment.

## MATLAB Environment

The experiments were conducted with MATLAB R2025b.

The code uses standard MATLAB table, matrix, plotting, and file I/O functions. The Mann-Whitney U test, Benjamini-Hochberg adjustment, and Cliff's delta are implemented directly in the MATLAB script.

## Quick Reproduction

For a lightweight verification run:

```matlab
cd code
run_reproduce_quick
```

This runs a 5-repetition benchmark and ablation check and regenerates publication figures from the included formal result files.

## Full Reproduction

To rerun the formal 30-repetition experiments:

```matlab
cd code
run_full_experiment
```

The full rerun may take substantially longer than the quick verification run.

## Reproducibility Notes

- Random seeds are fixed using `rng(20260618, 'twister')` and deterministic per-run seed offsets.
- The benchmark evaluates seven algorithms on six procedural warehouse maps.
- The ablation experiment evaluates four WAA-ACO variants.
- Lower AGVScore indicates better AGV-oriented route suitability.

## Suggested IEEE Access Data Statement

The simulation data, MATLAB scripts, statistical-test outputs, and figure-generation files associated with this manuscript are available at:

`https://github.com/YOUR-GITHUB-USERNAME/WAA-ACO-AGV-Path-Planning-Data`

Replace `YOUR-GITHUB-USERNAME` with the actual GitHub account name after the repository is created.

## Citation

If you use this dataset or code, please cite the associated manuscript and this repository.
