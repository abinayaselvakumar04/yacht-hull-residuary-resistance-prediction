# Yacht Hull Residuary Resistance Prediction

## Overview

This repository contains data and analysis related to the prediction of residuary resistance for sailing yacht hulls during their initial design phase. Accurate estimation of hull resistance is a fundamental requirement in naval architecture, as it directly determines the propulsive power needed to achieve a target speed and influences the overall performance and efficiency of the vessel.

The dataset used in this repository originates from the Delft Systematic Yacht Hull Series, developed at the Delft Ship Hydromechanics Laboratory. It was generated from 22 hull forms derived from a parent form, tested at varying speeds under full-scale conditions. The data captures the relationship between hull geometry coefficients and the resulting residuary resistance, expressed per unit weight of displacement.

## Dataset Description

The file `yacht_hydro.csv` contains 308 observations across 7 variables. Each row represents a single combination of hull geometry parameters and a specific Froude number (a dimensionless speed parameter), along with the corresponding residuary resistance measurement.

### Variables

| Column | Description | Unit |
|--------|--------------|------|
| LC | Longitudinal position of the center of buoyancy | Dimensionless |
| PC | Prismatic coefficient | Dimensionless |
| L/D | Length-displacement ratio | Dimensionless |
| B/Dr | Beam-draft ratio | Dimensionless |
| L/B | Length-beam ratio | Dimensionless |
| Fr | Froude number | Dimensionless |
| Rr | Residuary resistance per unit weight of displacement | Dimensionless |

The first six columns (LC, PC, L/D, B/Dr, L/B, Fr) serve as input features describing hull geometry and operating speed. The final column, Rr, is the target variable representing residuary resistance.

## Purpose and Applications

This dataset supports the following types of analysis:

- Regression modeling to predict residuary resistance from hull geometry and speed
- Exploratory analysis of the relationship between hull-form coefficients and hydrodynamic performance
- Benchmarking of machine learning and statistical regression techniques on a small, well-characterized engineering dataset
- Educational use in naval architecture, applied hydrodynamics, and data science coursework

## Repository Structure

```
.
├── yacht_hydro.csv    Raw dataset containing hull geometry and resistance measurements
└── README.md          Project documentation
```

## Usage

The dataset is provided in standard CSV format with a header row and can be loaded directly using common data analysis tools, for example:

```python
import pandas as pd

data = pd.read_csv("yacht_hydro.csv")
print(data.describe())
```

## Data Source and Attribution

The underlying measurements originate from the Delft Systematic Yacht Hull Series, a well-established reference dataset in naval architecture research, and are commonly distributed through public machine learning data repositories for regression benchmarking.

## License

This dataset is provided for research and educational purposes. Users should verify licensing terms of the original data source before use in commercial applications.
