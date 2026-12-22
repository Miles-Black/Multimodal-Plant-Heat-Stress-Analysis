# Multimodal-Plant-Heat-Stress-Analysis
# Multimodal Plant Heat Stress Analysis

## Overview
This repository contains the Python code and experimental data used for principal component analysis (PCA) and machine learning (ML) analysis of a multimodal wearable sensing platform for plant heat stress identification.

## Sensing Modalities
- Methanol (MeOH) – ppm
- Acetic acid (AA) – ppm
- Relative humidity (RH) – %RH

## Experimental Design
Six tomato plants were investigated, comprising three control and three heat-stressed plants. Measurements were collected over seven measurement days across a 15-day experimental period, yielding 14 treatment-group averages.

## Data Analysis
- Data standardization
- Principal component analysis (PCA)
- L2-regularized logistic regression
- Evaluation of seven sensor combinations
- Leave-one-day-out cross-validation
- Brier score evaluation

## Software Requirements
- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- OpenPyXL

## Instructions
1. Download or clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Place the experimental dataset in the same directory.
5. Run all cells sequentially to reproduce the analysis and figures.

## Associated Publication
This repository accompanies our manuscript on multimodal wearable sensing for plant heat stress monitoring.

## Author
Elvis Sangmen
Department of Electrical Engineering
The Pennsylvania State University, USA

## Citation
Please cite the associated publication when using this code or dataset.
