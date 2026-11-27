# Project 6 — Mental Health Distress Prediction Using Machine Learning

## Goal
Use the 2024 US National Health Interview Survey (NHIS) Sample Adult public-use data to predict the project-defined target `K6_TOTAL >= 5`.

This is a research/educational screening model, not a diagnostic tool.

## Download the dataset
The script downloads the official CDC/NCHS Sample Adult CSV ZIP automatically:
https://ftp.cdc.gov/pub/health_Statistics/nchs/Datasets/NHIS/2024/adult24csv.zip

Official 2024 NHIS documentation and codebook:
https://www.cdc.gov/nchs/nhis/documentation/2024-nhis.html

## Setup (Windows)
1. Install Python 3.10 or newer.
2. Extract this project ZIP.
3. Open Command Prompt or VS Code terminal in the extracted folder.
4. Create an environment (optional but recommended):
   `python -m venv .venv`
   `.venv\Scripts\activate`
5. Install packages:
   `pip install -r requirements.txt`
6. Run:
   `python mental_health_distress.py`

## Outputs
The script creates an `outputs` folder containing:
- `model_metrics.csv` — actual held-out test metrics
- `target_distribution.png` — target class distribution
- `confusion_matrix.png` — confusion matrix for the selected model
- `roc_curve.png` — ROC curve
- `feature_importance.png` — permutation feature importance
- `permutation_feature_importance.csv` — importance values
- `shap_summary.png` and `shap_bar.png` — SHAP plots, if SHAP completes successfully
- `predictors_used.csv` — exact feature columns found and used
- `best_model.joblib` — saved best model
- `test_predictions.csv` — held-out test predictions

## K6 target definition
NHIS K6 item response values are expected to be:
1 = all of the time, 2 = most of the time, 3 = some of the time,
4 = a little of the time, 5 = none of the time.
They are converted to item scores 4, 3, 2, 1, 0 and summed. A respondent is included only when all six K6 responses are valid. The target is 1 if total K6 score is at least 5; otherwise it is 0.

## Important methodological notes
- The six K6 items and their total are excluded from predictors to prevent target leakage.
- The script uses a stratified 80/20 train/test split and compares Logistic Regression and Random Forest.
- Accuracy alone can be misleading if classes are imbalanced. Consider precision, recall, F1-score and ROC-AUC together.
- The script uses a candidate list of NHIS columns and prints/saves the exact columns it finds. Verify `predictors_used.csv` against the official codebook before submitting. If a desired feature is not found, add the exact column name from the codebook to `PREDICTOR_CANDIDATES`.
- NHIS is a complex survey. This starter project evaluates predictive performance on an ordinary stratified split; it does not claim nationally representative population estimates or fully account for survey design weights.
- The script replaces common special response codes with missing values. Review each selected feature's codebook entries and adjust missing-value handling where necessary.
- The project threshold K6 >= 5 is the threshold specified in the assignment. State it as the project's operational definition of elevated distress, not a clinical diagnosis.
- Report only metrics produced by your run. No accuracy or model result is pre-filled because results must come from the actual dataset and execution.

## Suggested report structure
1. Abstract
2. Introduction and problem statement
3. Objectives
4. Dataset and selected variables
5. Data cleaning and K6 target construction
6. Methodology and model descriptions
7. Evaluation metrics
8. Results with generated plots
9. Explainability using permutation importance and SHAP
10. Limitations, ethics, and conclusion
