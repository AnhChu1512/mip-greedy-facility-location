# Hybrid MIP-Greedy Optimization for Facility Location Planning

### Bachelor's Thesis | BSc Business Analytics | University of Amsterdam

**Author:** Anh Chu  
**Date:** June 2026  
**Supervisor:** Britt van Veggel  
**Research organization:** Analytics for a Better World Institute

## Overview

This repository contains the Python implementation and written thesis for my Bachelor's research project at the University of Amsterdam.

The study evaluates whether combining Mixed Integer Programming (MIP) with a greedy heuristic can improve computational efficiency when generating trade-off curves for p-median facility location problems.

The proposed approach is evaluated through a case study of emergency shelter location planning in Da Nang, Vietnam.

## Research Question

"How does combining MIP with a greedy approach to generate a trade-off curve for a p-median facility location problem perform compared to conventional methods in terms of computation time and solution quality?"

## Methodology

Two optimization approaches were implemented and compared:

**1. Hybrid MIP-Greedy Approach**
- Solve an initial MIP to determine a feasible shelter configuration.
- Apply a greedy addition heuristic to order the selected facilities.
- Generate a sequence of facility configurations without repeatedly solving the full MIP, and obtaining a trade-off curve between solution quality and computation time as a result.

**2. Regular MIP Benchmark**
- Solve a conventional p-median MIP separately for each number of facilities.
- Generate a benchmark trade-off curve for solution quality and computation time.

Both approaches were evaluated on the same geographical case study and population data.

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
| Hybrid-greedy total computation time for full curve generation | 672.22 seconds |
| Regular MIP total computation time for full curve generation | 883.00 seconds |
| Computation time reduction | 23.97% |
| Mean relative deviation | 2.97% |
| Maximum relative deviation | 6.81% |

The hybrid-greedy approach generated the complete trade-off curve with lower total computation time while approximating the results of the benchmark relatively closely.

Its computational advantage was most apparent when generating a large number of facility configurations.

## Visualizations

### Study Area and Candidate Locations

![Study Area](figures/kmeans_shelters_map.png)

### Solution Quality Comparison

![Solution Quality](figures/trade_off_curves.png)

### Computation Time Comparison

![Computation Time](figures/cumulative_runtimes.png)

## Repository Contents

- `notebooks/` — Python notebook containing the thesis' methodology implementation in code.
- `thesis/` — Full written Bachelor's thesis.
- `figures/` — Selected research visualizations.
- `requirements.txt` — Python dependencies.

## Reproducibility

The implementation was developed in Google Colab using Python and Gurobi.

Reproducing the experiments requires the relevant Python dependencies, input datasets, and a suitable Gurobi license.

The notebook may require adjustments to file paths, environment configuration, and the source code itself before execution outside the original Colab environment.

Very small deviations in runtime and optimization result may occur over the course of multiple executions, but the overall findings are consistent. 

## Limitations

The study uses a single geographical case study, generated candidate shelter locations, and geodesic distances rather than road-network travel times.

The results should therefore be interpreted as an evaluation of the proposed optimization approach rather than a deployment-ready emergency shelter planning system.

## Full Thesis

The complete research methodology, results, discussion, and references are available in:

[Read the Bachelor's Thesis](thesis/Chu_Anh_14957914_BSc_BAN.pdf)

## Acknowledgments

This thesis was completed at the University of Amsterdam under the supervision of Britt van Veggel, based on a research topic provided by the Analytics for a Better World Institute.
