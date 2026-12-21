# Hydrological modelling and Pareto-based screening

Python-based hydrological modelling and Pareto-screening framework for identifying critical urban flood scenarios under deep uncertainty.

This repository contains the Python scripts accompanying a manuscript prepared for submission to *Environmental Modelling & Software*.

## Workflow

The framework consists of four steps:

1. **Excess rainfall generation:** NRCS Curve Number method for different rainfall scenarios, land-cover classes and antecedent moisture conditions.
2. **Spatial preprocessing:** Watershed delineation, travel-time calculations and instantaneous unit hydrograph (IUH) generation using ArcGIS Pro.
3. **Runoff generation:** Convolution of excess rainfall hyetographs and IUHs to generate runoff hydrographs.
4. **Pareto screening:** Calculation of temporal moments and identification of non-dominated scenarios based on peak discharge, temporal variance and absolute skewness.

Pareto screening is performed separately for each watershed, with all three objectives maximized.

## Scripts

- `01_NRCS_excess_rainfall.ipynb`
- `02_Spatial_preprocessing_IUH.ipynb`
- `03_Runoff_convolution.ipynb`
- `04_Temporal_moments_pareto_screening.ipynb`

Scripts should be executed in the order listed above.

## Requirements

- Python 3.11.8
- ArcGIS Pro 3.3 with Spatial Analyst
- NumPy, Pandas, Matplotlib and openpyxl

Input paths and model parameters should be adjusted before execution.

## Data Availability

The framework requires rainfall data, normalized hyetographs, elevation data, land-cover information and watershed outlet locations. Data sources and modelling assumptions are described in the associated manuscript.

## Citation

Tunjic Ekeroth, S., et al. (unpublished). 
*[From prediction to exploration: Pluvial flood hazards under deep uncertainty]*

Manuscript prepared for submission to Environmental Modelling & Software.

## Contact

Sara Tunjic Ekeroth  
KTH Royal Institute of Technology, Sweden
