# CHD2019 – Health Data Science Pipeline

This repository contains an end-to-end health data science pipeline analysing
risk factors associated with coronary heart disease (CHD) using the CHD2019 dataset.

The project demonstrates a reproducible and methodologically rigorous workflow
that emphasises data governance, statistical interpretability, validation, and
responsible analysis of observational health data.

---

## Project Overview

The analysis follows a structured, multi-stage health data science workflow
consistent with best practices in applied health research and NHS-style analytics.

Rather than focusing solely on predictive performance, this project prioritises:
- transparent data provenance and auditability
- clearly documented data cleaning decisions
- interpretable statistical modelling
- robustness, validation, and uncertainty assessment
- responsible interpretation of observational findings

---

## Dataset

- **Source:** CHD2019 cardiovascular dataset  
- **Domain:** Cardiovascular disease  
- **Observations:** 462 individuals  
- **Data type:** Structured clinical and behavioural variables  

Raw source files are preserved separately to maintain data provenance. All
downstream analyses are conducted on explicitly cleaned and documented
analysis-ready data.

---

## Repository Structure

chd2019-health-data-science-pipeline/ ├── README.md ├── 01_data_audit_and_provenance.ipynb ├── 02_data_cleaning_and_preprocessing.ipynb ├── 03_exploratory_analysis_and_clinical_context.ipynb ├── 04_statistical_modelling_and_inference.ipynb ├── 05_model_validation_and_robustness.ipynb └── 06_interpretation_limitations_and_implications.ipynb

---

## Notebooks

### 01_data_audit_and_provenance.ipynb

This notebook focuses on initial data inspection and audit:

- Loading and inspection of the raw dataset
- Review of variable definitions and data structure
- Assessment of completeness and basic data quality
- Documentation of issues prior to any data modification

This notebook establishes data provenance and transparency before downstream
analysis.

---

### 02_data_cleaning_and_preprocessing.ipynb

This notebook documents explicit data cleaning and preprocessing decisions:

- Removal of non-analytic artefacts
- Encoding of categorical variables
- Verification of data types and ranges
- Creation of a reproducible, analysis-ready dataset

All cleaning decisions are clearly motivated and recorded.

---

### 03_exploratory_analysis_and_clinical_context.ipynb

This notebook performs exploratory and descriptive analysis:

- Distributional analysis of key cardiovascular risk factors
- Stratification by CHD outcome
- Non-parametric group comparisons where appropriate
- Clinically informed interpretation of observed patterns

The purpose of this notebook is understanding and contextualisation, not modelling.

---

### 04_statistical_modelling_and_inference.ipynb

This notebook develops core statistical models:

- Multivariable logistic regression modelling
- Estimation and interpretation of odds ratios with confidence intervals
- Assessment of non-linearity and interaction effects
- Multicollinearity diagnostics

Models are selected for interpretability rather than predictive optimisation.

---

### 05_model_validation_and_robustness.ipynb

This notebook evaluates the stability and robustness of modelling conclusions:

- Bootstrap-based uncertainty assessment
- Sensitivity to covariate adjustment choices
- Influence and leverage diagnostics
- Calibration of predicted CHD risk

This notebook examines how reliable and fragile model estimates may be.

---

### 06_interpretation_limitations_and_implications.ipynb

This notebook synthesises findings across the pipeline:

- Integrated interpretation of results
- Discussion of observational limitations and residual confounding
- Consideration of bias, fairness, and generalisability
- Reflection on implications for research and practice

No new modelling is introduced.

---

## Key Principles Demonstrated

- Transparent and reproducible health data workflows
- Separation of data audit, cleaning, analysis, and interpretation
- Interpretable statistical modelling
- Robustness and validation beyond model fitting
- Responsible handling of observational health data

---

## Disclaimer

This project is intended for educational and demonstrative purposes only.

All analyses are observational and are **not** intended for clinical
decision-making.

---

## Author

Hira Sahi  