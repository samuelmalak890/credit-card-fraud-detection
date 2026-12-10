# Credit Card Fraud Detection

An end-to-end machine learning project for detecting fraudulent credit card transactions using Random Forest classification.

The project investigates model performance under two different evaluation strategies:
- Stratified Random Split
- Chronological Temporal Split

The temporal experiment provides a more realistic evaluation of how a fraud detection model may perform on future transactions.

---

## Project Overview

Credit card fraud detection is a highly imbalanced binary classification problem.

The objective of this project is to identify fraudulent transactions while controlling false positives and missed fraud cases.

### Dataset

- Source: Kaggle - Credit Card Fraud Detection
- Original records: 284,807
- Features: 30 input columns
- Target: `Class`
- Fraud class: `1`
- Legitimate class: `0`

After removing exact duplicate rows:

- Records: 283,726
- Legitimate transactions: 283,253
- Fraudulent transactions: 473
- Fraud rate: approximately 0.1667%

Dataset source:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

---

## Project Workflow

1. Data loading and inspection
2. Data quality checks
3. Duplicate analysis and removal
4. Exploratory data analysis
5. Handling class imbalance
6. Train, validation, and test splitting
7. Model comparison
8. Threshold optimization using validation data
9. Final test evaluation
10. Temporal validation
11. Error analysis
12. Feature importance analysis
13. Random versus temporal comparison
14. Model artifact generation

---

## Machine Learning Models

The initial model comparison included:

- Logistic Regression
- Random Forest
- Extra Trees

Random Forest was selected as the primary model family based on validation performance.

The project then evaluated Random Forest using both random and chronological splitting strategies.

---

## Experimental Results

### Random Split

| Metric | Result |
|---|---:|
| Threshold | 0.1600 |
| Precision | 0.8358 |
| Recall | 0.7887 |
| F1-Score | 0.8116 |
| ROC-AUC | 0.9684 |
| PR-AUC | 0.8098 |

### Temporal Split

| Metric | Result |
|---|---:|
| Threshold | 0.3200 |
| Precision | 0.9070 |
| Recall | 0.7500 |
| F1-Score | 0.8211 |
| ROC-AUC | 0.9282 |
| PR-AUC | 0.7692 |

### Comparison

The temporal experiment achieved higher precision and F1-score, while the random split achieved higher recall, ROC-AUC, and PR-AUC.

The temporal experiment is emphasized because it evaluates the model on transactions occurring after the training and validation periods.

The thresholds were selected independently using their respective validation sets. Therefore, threshold-dependent metrics represent different operating points.

---

## Error Analysis

The temporal test evaluation produced:

| Outcome | Count |
|---|---:|
| True Negatives | 42,501 |
| False Positives | 4 |
| False Negatives | 13 |
| True Positives | 39 |

The model detected 39 out of 52 fraudulent transactions in the temporal test set.

Error analysis was conducted to inspect false positives and false negatives, including their transaction amounts and predicted fraud probabilities.

---

## Feature Importance

Feature importance was extracted from the temporal Random Forest model.

The five most important features were:

1. V10
2. V14
3. V4
4. V12
5. V17

These rankings describe how the trained model used the available features. They do not establish causal relationships.

---

## Repository Structure

```text
credit-card-fraud-detection/
|
|-- artifacts/
|   |-- random_split/
|   |-- temporal_split/
|   |-- feature_importance/
|   |-- error_analysis/
|   |-- model_comparison/
|
|-- notebooks/
|-- reports/
|-- images/
|
|-- requirements.txt
|-- .gitignore
|-- LICENSE
|-- README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Download the dataset from Kaggle and place `creditcard.csv` in the notebook's expected data location.

Run the notebook in Kaggle or Jupyter Notebook.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook / Kaggle

---

## Limitations

- The dataset contains anonymized PCA-transformed features.
- Feature importance does not explain the real-world meaning of anonymized variables.
- The dataset is highly imbalanced.
- Historical performance does not guarantee future performance.
- Further testing, monitoring, and calibration are required before real-world deployment.

---

## Reproducibility and Evaluation Integrity

- The test sets were kept separate from model training and threshold selection.
- Threshold optimization was performed using validation data only.
- Random and temporal experiments were evaluated independently.
- The temporal split preserves chronological ordering and keeps identical timestamps together.

---

## License

This project is licensed under the MIT License.
