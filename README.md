# Explainable Machine Learning for Predicting Incomplete Basic Childhood Immunization in Ethiopia

## Overview

This repository contains the data preprocessing, machine learning development, temporal validation, and explainability materials for the study **"Explainable Machine Learning for Predicting Incomplete Basic Childhood Immunization in Ethiopia: A Temporal Validation Study."**

The study uses data from four Ethiopian Demographic and Health Surveys (EDHS): 2005, 2011, 2016, and 2024/25. It develops and evaluates explainable machine learning models to predict incomplete basic childhood immunization among children aged 12–23 months.

The study aims to assess the predictive value of routinely collected household survey variables, compare different machine learning algorithms, evaluate model performance on a later survey round, and explain the factors contributing to model predictions.

## Study Objectives

The main objectives are to:

1. Harmonize and pool data from four EDHS survey rounds.
2. Develop machine learning models for predicting incomplete basic childhood immunization.
3. Compare the predictive performance of different machine learning algorithms.
4. Evaluate temporal generalizability using the 2024/25 EDHS as an independent test dataset.
5. Apply SHapley Additive exPlanations (SHAP) to interpret model predictions.
6. Examine model performance across relevant population subgroups.

## Repository Structure

```text
explainable-ml-childhood-immunization-ethiopia/
│
├── README.md
│
├── notebooks/
│   ├── EDHS_Immunization_Pooled_Preprocessing_Corrected.ipynb
│   └── EDHS_Immunization_Model_Development (1).ipynb
│
└── results/
    ├── Table1_sample_flow.csv
    ├── dev_cv_tuning_summary.csv
    ├── leave_one_survey_out_selected.csv
    ├── run_metadata.json
    ├── shap_importance_by_variable.csv
    ├── fig_confusion_matrix_selected.png
    ├── fig_roc_pr_calibration.png
    ├── fig_shap_bar_by_variable.png
    ├── fig_shap_bar_onehot.png
    ├── fig_shap_beeswarm.png
    └── selected_model_CatBoost.joblib
```

## Notebooks

### 1. EDHS Pooled Data Preprocessing

**File:** `EDHS_Immunization_Pooled_Preprocessing_Corrected.ipynb`

This notebook covers the preparation and harmonization of the four EDHS survey datasets.

Main activities include:

- Loading and processing the four survey rounds.
- Harmonizing variables across survey years.
- Standardizing child, maternal, household, and immunization variables.
- Constructing the childhood immunization outcome.
- Combining the harmonized survey datasets.
- Generating the model ready dataset.
- Producing data quality checks and descriptive summaries.

### 2. Machine Learning Model Development

**File:** `EDHS_Immunization_Model_Development (1).ipynb`

This notebook contains the machine learning development and evaluation workflow.

Main activities include:

- Preparing development and temporal test datasets.
- Applying preprocessing within the model development workflow.
- Comparing seven machine learning algorithms.
- Performing cluster aware cross validation and hyperparameter tuning.
- Selecting the final model using development data.
- Evaluating the selected model on the 2024/25 temporal test dataset.
- Assessing predictive performance and uncertainty.
- Conducting leave one survey out and subgroup analyses.
- Applying SHAP for model interpretation.
- Generating performance tables and figures.

## Study Design and Model Evaluation

The study uses four EDHS survey rounds:

| Survey year | Role |
|---|---|
| 2005 | Model development |
| 2011 | Model development |
| 2016 | Model development |
| 2024/25 | Independent temporal test |

The development data consist of the 2005, 2011, and 2016 survey rounds. The 2024/25 survey is reserved for temporal evaluation.

The analytical sample contains 7,661 children aged 12–23 months with known status for the selected basic immunization antigens.

Incomplete basic immunization is defined as missing at least one of the following antigens:

- BCG
- DPT3 or pentavalent-3
- Polio-3
- Measles-1

Model evaluation includes discrimination, classification performance, calibration, cluster bootstrap confidence intervals, and subgroup assessment.

## Machine Learning Algorithms

The study compares seven machine learning approaches:

- CatBoost
- XGBoost
- LightGBM
- Random Forest
- Support Vector Machine
- Logistic Regression
- Decision Tree

CatBoost was selected as the final model based on its development performance.

## Explainable Artificial Intelligence

SHAP is used to interpret the selected CatBoost model.

The analysis examines the contribution of predictors to model outputs, including:

- Region
- Antenatal care visits
- Place of delivery
- Household wealth
- Maternal education
- Residence

SHAP values describe model behavior and should not be interpreted as causal effects.

## Results and Outputs

The `results/` directory contains the generated analytical outputs.

| File | Description |
|---|---|
| `Table1_sample_flow.csv` | Study sample flow |
| `dev_cv_tuning_summary.csv` | Development cross validation and tuning summary |
| `leave_one_survey_out_selected.csv` | Leave one survey out evaluation |
| `run_metadata.json` | Model run metadata |
| `shap_importance_by_variable.csv` | SHAP importance aggregated by variable |
| `fig_confusion_matrix_selected.png` | Selected model confusion matrix |
| `fig_roc_pr_calibration.png` | ROC, precision recall, and calibration plots |
| `fig_shap_bar_by_variable.png` | SHAP importance by original variable |
| `fig_shap_bar_onehot.png` | SHAP importance for encoded predictors |
| `fig_shap_beeswarm.png` | SHAP beeswarm visualization |
| `selected_model_CatBoost.joblib` | Serialized selected CatBoost model |

### Selected Model Performance

On the independent 2024/25 temporal test dataset, the selected CatBoost model achieved:

- ROC AUC: 0.785
- PR AUC: 0.916
- Precision: 0.939
- Recall: 0.411
- Specificity: 0.916
- Brier score: 0.272

These results indicate moderate discrimination, high precision, limited sensitivity, and suboptimal probability calibration under temporal validation.

## Data Availability and Reproducibility

The EDHS datasets are available through the [DHS Program](https://dhsprogram.com/), subject to registration and approval of a data request.

The original DHS microdata are not redistributed in this repository. Researchers should obtain their own authorized access to the datasets.

The notebooks provide the analytical workflow, while the results directory contains selected generated outputs.

Researchers seeking to reproduce the analysis should obtain the required EDHS datasets and configure the data paths in the notebooks before execution.

## Software and Libraries

The analysis uses Python and machine learning and data analysis libraries, including:

- Python
- pandas
- NumPy
- scikit-learn
- CatBoost
- XGBoost
- LightGBM
- SHAP
- Matplotlib
- Seaborn
- Joblib

## Limitations

The model uses variables available in the EDHS household surveys and may not capture important supply side factors such as vaccine availability, outreach services, and health facility accessibility.

The temporal evaluation also indicates that model performance and calibration may change across survey periods. Further external validation, recalibration, and evaluation in intended programmatic settings are needed before operational use.

## Ethical Considerations

This study is based on secondary analysis of de-identified EDHS data obtained through the DHS Program. Data access and use are subject to DHS Program conditions.

## Citation

If you use this repository or its analytical workflow, please cite the associated research article when it becomes available.

**Study title:** Explainable Machine Learning for Predicting Incomplete Basic Childhood Immunization in Ethiopia: A Temporal Validation Study.

**Author:** Habtamu Hunegnaw Limenih  
**Affiliation:** Department of Information Technology, Debark University, Ethiopia.

## License

A license for reuse and redistribution should be added after the authors select an appropriate license. Access to the code does not grant permission to redistribute DHS microdata.
