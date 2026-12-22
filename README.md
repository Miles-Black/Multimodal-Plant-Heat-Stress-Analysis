# Multimodal-Plant-Heat-Stress-Analysis
**A Wearable Multimodal Platform for Monitoring Plant Heat Stress via Leaf VOCs and Relative Humidity**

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

This repository accompanies the manuscript entitled:

**A Wearable Multimodal Platform for Monitoring Plant Heat Stress via Leaf VOCs and Relative Humidity**

## Authors

- Elvis D. Sangmen
- Vinay Kammarchedu
- Lana Joharji
- Matthew Randa
- Sandra Senyo Fometu
- Ruairidh J. H. Sawers
- Aida Ebrahimi

## Affiliations

- The Pennsylvania State University, USA
- King Fahd University of Petroleum and Minerals, Saudi Arabia

## Corresponding Author

Dr. Aida Ebrahimi  
Department of Electrical Engineering  
The Pennsylvania State University  
Email: sue66@psu.edu

## Citation

If you use this code or dataset in your research, please cite the associated publication.

Manuscript currently under review. Publication details and DOI will be updated upon publication.
