# Hybrid MIP-Greedy Optimization for Facility Location Planning

### Bachelor's Thesis | BSc Business Analytics | University of Amsterdam

**Author:** Anh Chu  
**Date:** June 2026  
**Supervisor:** Britt van Veggel  
**Research context:** Analytics for a Better World Institute

## Overview

This repository contains the Python implementation and written thesis for my Bachelor's research project at the University of Amsterdam.

The study evaluates whether combining Mixed Integer Programming (MIP) with a greedy heuristic can improve computational efficiency when generating trade-off curves for p-median facility location problems.

The proposed approach is evaluated through a case study of emergency shelter location planning in Da Nang, Vietnam.

## Research Question

How does combining MIP with a greedy approach to generate trade-off curves for a p-median facility location problem compare to conventional methods in terms of computation time and solution quality?

## Methodology

Two optimization approaches were implemented and compared:

**1. Hybrid MIP-Greedy Approach**
- Solve an initial MIP to determine a feasible shelter configuration.
- Apply a greedy addition heuristic to order the selected facilities.
- Generate a sequence of facility configurations without repeatedly solving the full MIP.

**2. Regular MIP Benchmark**
- Solve a conventional p-median MIP separately for each number of facilities.
- Generate benchmark trade-off curves for solution quality and computation time.

Both approaches were evaluated on the same geographical case study and input data.

## Technologies

- Python
- Gurobi / Gurobipy
- Pandas and NumPy
- GeoPandas, Rasterio, and Shapely
- Scikit-learn
- Matplotlib and Seaborn
- Google Colab

## Key Results

| Metric | Result |
|---|---|
| Hybrid total computation time | 672.22 seconds |
| Regular MIP total computation time | 883.00 seconds |
| Computation time reduction | 23.97% |
| Mean relative deviation | 2.97% |
| Maximum relative deviation | 6.81% |

The hybrid approach generated the complete trade-off curve with lower total computation time while maintaining relatively close agreement with the benchmark.

Its computational advantage was most apparent when generating a large number of facility configurations.

## Visualizations

### Study Area and Candidate Locations

![Study Area](figures/study_area.png)

### Solution Quality Comparison

![Solution Quality](figures/solution_quality.png)

### Computation Time Comparison

![Computation Time](figures/runtime_comparison.png)

## Repository Contents

- `notebooks/` — Colab notebook containing the Python implementation.
- `thesis/` — Full written Bachelor's thesis.
- `figures/` — Selected research visualizations.
- `requirements.txt` — Python dependencies, if included.

## Reproducibility

The implementation was developed in Google Colab using Python and Gurobi.

Reproducing the experiments requires the relevant Python dependencies, input datasets, and a suitable Gurobi license.

The notebook may require adjustments to file paths and environment configuration before execution outside the original Colab environment.

## Limitations

The study uses a single geographical case study, generated candidate shelter locations, and geodesic distances rather than road-network travel times.

The results should therefore be interpreted as an evaluation of the proposed optimization approach rather than a deployment-ready emergency shelter planning system.

## Full Thesis

The complete research methodology, results, discussion, and references are available in:

[Read the Bachelor's Thesis](thesis/Anh_Chu_BSc_Thesis.pdf)

## Acknowledgments

This thesis was completed at the University of Amsterdam under the supervision of Britt van Veggel, within the research context of the Analytics for a Better World Institute.
