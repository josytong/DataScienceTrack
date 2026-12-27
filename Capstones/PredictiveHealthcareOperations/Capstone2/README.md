# Capstone 2: Predictive Healthcare Operations & Capacity Analytics

## Project Overview

This project uses California hospital financial and utilization data from the California Department of Health Care Access and Information (HCAI) to investigate patterns in hospital operations and develop predictive analytics for healthcare capacity and performance.

The dataset covers quarterly hospital information from **2021 Q1 through 2026 Q1**.

## Project Structure

```text
Capstone2/
├── data/
│   └── processed/
│       └── hcai_hospital_data_clean.csv
├── docs/
│   ├── Capstone2_Final_Project_Report.pdf
│   └── Capstone2_Proposal.docx
├── notebooks/
│   ├── 01_data_acquisition_and_understanding.ipynb
│   ├── 02_data_wrangling.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_preprocessing_and_training.ipynb
│   └── 05_modeling.ipynb
├── reports/
│   ├── figures/
│   │   ├── discharge_distribution.png
│   │   ├── bed_capacity_vs_discharges.png
│   │   ├── correlation_heatmap.png
│   │   ├── validation_model_comparison.png
│   │   ├── permutation_feature_importance.png
│   │   ├── residual_distribution.png
│   │   └── actual_vs_predicted.png
│   └── modeling/
│       ├── validation_model_comparison.csv
│       ├── final_test_metrics.csv
│       ├── test_predictions_and_residuals.csv
│       └── permutation_feature_importance.csv
│   └── model_metrics.csv
├── slides/
│   └── Capstone2_Final_Presentation.pptx
└── README.md
```

## Data

The project uses **21 quarterly HCAI datasets** covering 2021 Q1 through 2026 Q1.

After combining the files:

- **9,179 hospital-quarter records**
- **159 variables**
- **21 reporting periods**

The HCAI data structure changed during the study period. Files from 2021 Q1–2023 Q4 contain 133 variables, while files from 2024 Q1–2026 Q1 contain 146 variables.

## Data Wrangling

The Data Wrangling stage included:

- Loading and combining the 21 quarterly datasets
- Reviewing dataset structure and variables
- Checking reporting periods
- Identifying schema changes
- Checking for duplicate records
- Investigating missing values
- Standardizing text and date fields
- Investigating negative financial values
- Checking hospital bed-count consistency
- Identifying potential statistical outliers
- Performing a final data-quality check
- Saving the processed dataset

### Data Quality Results

- Exact duplicate rows: **0**
- Duplicate facility-quarter records: **0**
- Total missing values: **194,694**
- Potentially inconsistent bed-count records: **120**
- Potential outliers were identified but retained because extreme values may represent legitimate differences between hospitals.

Missing values, negative values, and potential outliers were not automatically removed because their validity depends on the HCAI variable definitions and the characteristics of individual hospitals.

## Exploratory Data Analysis

The EDA stage examines the distribution and relationships of variables relevant to the project question, with particular attention to **hospital capacity, utilization, and total discharges (`DIS_TOT`)**.

The analysis includes:

- Univariate analysis of numerical and categorical features
- Descriptive statistics and skewness
- Distribution visualizations for selected numerical variables
- Frequency analysis of categorical variables
- Relationship analysis between `DIS_TOT` and selected capacity/utilization variables
- Pearson correlation analysis
- Multicollinearity screening
- Identification of potential outliers and unusual data patterns
- Identification of potential target leakage
- Evaluation of candidate features for subsequent modeling

### Key EDA Findings

The EDA indicates that:

- Hospital capacity varies substantially across facilities.
- `LIC_BEDS`, `AVL_BEDS`, and `STF_BEDS` are relevant measures of hospital capacity.
- Discharge and utilization variables have strong positive relationships with `DIS_TOT`.
- Several operational, utilization, and financial variables are highly correlated and may contain redundant information.
- `DIS_TOT` is right-skewed and includes legitimate observations from high-volume hospitals.
- Missingness varies substantially across attributes and reporting periods.
- Identifier and contact fields are not meaningful predictive features.
- Discharge component variables require careful evaluation because they may introduce target leakage.
- Engineered capacity measures, such as a bed-availability ratio, may be appropriate candidates for further evaluation during feature engineering.

These findings provide the foundation for preprocessing, feature selection, feature engineering, and predictive modeling.

## Preprocessing and Training Data Development

The preprocessing stage prepared the data for predictive modeling.

The work included:

- Selecting candidate predictive features
- Defining the prediction target as `DIS_TOT_NEXT_QTR`
- Engineering features using historical hospital information
- Handling missing values
- Encoding categorical variables
- Scaling numerical features
- Preparing model-ready feature and target datasets
- Splitting the data chronologically into training, validation, and test datasets

### Dataset Splits

| Dataset | Observations |
|---|---:|
| Training | 6,087 |
| Validation | 1,302 |
| Test | 1,306 |

A chronological split was used to preserve the time sequence of quarterly hospital data and evaluate how well the models predict future observations.

The preprocessing pipeline produced **88 model features** for the modeling stage.

## Predictive Modeling

The modeling stage develops and evaluates regression models to predict next-quarter hospital total discharges (`DIS_TOT_NEXT_QTR`).

The modeling process included:

- Loading and verifying the six preprocessed feature and target datasets.
- Checking feature and target row alignment.
- Establishing a median-based `DummyRegressor` baseline.
- Training and evaluating three regression models:
  - Ridge Regression
  - Random Forest Regressor
  - HistGradientBoosting Regressor
- Comparing model performance using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R².
- Comparing hyperparameter candidates using validation performance.
- Selecting the final model based on the lowest validation MAE.
- Evaluating the selected model on the held-out test dataset.
- Reviewing residuals and permutation feature importance.

### Validation Model Comparison

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge Regression | 85.074 | 194.450 | 0.992 |
| HistGradientBoosting | 86.069 | 198.832 | 0.992 |
| Random Forest | 86.417 | 198.300 | 0.992 |
| Median Baseline | 1,623.909 | 2,405.282 | -0.170 |

Ridge Regression was selected as the final model because it achieved the lowest validation MAE.

### Final Model: Ridge Regression

The selected model used `alpha = 1.0`.

Its performance on the held-out test dataset was:

| Metric | Test Result |
|---|---:|
| MAE | 79.600 |
| RMSE | 158.885 |
| R² | 0.995 |

The test results indicate that the model explains a high proportion of the variation in next-quarter discharge volume and has an average absolute prediction error of approximately 80 discharges.

### Key Modeling Findings

- Ridge Regression achieved the lowest validation MAE among the evaluated models.
- The final model performed well on the held-out test dataset.
- Previous-quarter total discharges (`DIS_TOT_PREV_QTR`) was the strongest predictive feature according to permutation feature importance.
- Licensed beds, patient days, and available beds also contributed to predictive performance.
- Residual analysis was used to examine prediction errors and identify observations with larger deviations.

Permutation feature importance indicates predictive usefulness, not a causal relationship.

### Modeling Implications

The results suggest that historical discharge activity and hospital capacity/utilization measures can provide useful information for forecasting future discharge volume.

These predictions may support hospital staffing, patient-flow, and capacity planning discussions. They should be used as an additional planning input rather than as a direct measure of capacity shortages.

## Current Status

**Completed:**

- Data Acquisition and Understanding
- Data Wrangling
- Exploratory Data Analysis
- Preprocessing and Training Data Development
- Predictive Model Development and Evaluation

**Final Deliverables:**

- Final project report
- Final presentation
- Model metrics documentation
- Organized and documented project notebooks

## Notebooks

### Data Acquisition and Understanding

[`notebooks/01_data_acquisition_and_understanding.ipynb`](notebooks/01_data_acquisition_and_understanding.ipynb)

Documents the acquisition of HCAI quarterly hospital datasets and the initial understanding of the data, including its structure, variables, and reporting periods.

### Data Wrangling

[`notebooks/02_data_wrangling.ipynb`](notebooks/02_data_wrangling.ipynb)

Documents the process of combining, cleaning, validating, and preparing the HCAI quarterly datasets.

### Exploratory Data Analysis

[`notebooks/03_exploratory_data_analysis.ipynb`](notebooks/03_exploratory_data_analysis.ipynb)

Documents the investigation of feature distributions, categorical variables, relationships with `DIS_TOT`, Pearson correlations, multicollinearity, and key EDA findings.

### Preprocessing and Training Data Development

[`notebooks/04_preprocessing_and_training.ipynb`](notebooks/04_preprocessing_and_training.ipynb)

Documents the selection of candidate features, feature engineering, missing-value handling, categorical encoding, numerical feature scaling, and preparation of chronological training, validation, and test datasets.

### Modeling

[`notebooks/05_modeling.ipynb`](notebooks/05_modeling.ipynb)

Documents the development and evaluation of the baseline and three regression models, hyperparameter comparison, final model selection, held-out test evaluation, residual analysis, and permutation feature importance.

## Processed Dataset

The cleaned and combined dataset is saved as:

`data/processed/hcai_hospital_data_clean.csv`

## Model Metrics

Model comparison results, final model configuration, and evaluation metrics are documented in:

`reports/model_metrics.csv`
