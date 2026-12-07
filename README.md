# PRCP-1027: Skin Disorder Prediction Using Machine Learning

**Project Code:** PRCP-1027  
**Domain:** Healthcare — Dermatology  
**Submitted By:** Pradeep Nalawade  

---

## Problem Statement

The differential diagnosis of erythemato-squamous diseases is a challenging problem in dermatology. All six diseases in this group share clinical features such as erythema and scaling with minimal outward differences, and even histopathological features overlap heavily—especially in early stages.

This project analyzes clinical and histopathological patient records from the Dermatology dataset (`dataset_35_dermatology.csv`) to build machine learning classification models that predict the skin disease category and support faster, more reliable clinical diagnosis.

---

## Dataset Overview

- **File:** `dataset_35_dermatology.csv`
- **Records:** 366 patient records
- **Features:** 34 input attributes (33 clinical & histopathological attributes + `Age`)
- **Target (`class`):** 6 erythemato-squamous disease categories:
  1. Psoriasis
  2. Seboreic dermatitis
  3. Lichen planus
  4. Pityriasis rosea
  5. Chronic dermatitis
  6. Pityriasis rubra pilaris

> **Note:** The `Age` column contains 8 `'?'` placeholder values, which are converted to missing values and handled via median imputation inside the modeling pipeline to prevent data leakage.

---

## Project Workflow

1. **Data Quality Checks & EDA (Task 1):** Checked missing values, `'?'` placeholders in `Age`, duplicate records, target class distribution, feature distributions, age analysis, outliers, and feature correlations.
2. **Data Preprocessing (Task 2):** Treated `'?'` values in `Age`, converted `Age` to numeric, separated features and target (`X`/`y`), performed train-test split, and applied feature scaling.
3. **Model Building & Evaluation:** Trained and evaluated six classification algorithms using Accuracy, Precision, Recall, weighted F1-Score, Classification Report, and Confusion Matrix:
   - Support Vector Machine (SVM)
   - Logistic Regression
   - Random Forest
   - Decision Tree
   - Gradient Boosting
   - K-Nearest Neighbors (KNN)
4. **Hyperparameter Tuning:** Optimized candidate models using `GridSearchCV` with 5-fold cross-validation.
5. **Feature Importance & Clinical Insights (Task 3):** Analyzed key clinical and histopathological predictors and compiled practical diagnostic suggestions for doctors.

---

## Model Comparison Results

| Model | Accuracy | Precision | Recall | F1 Score |
| :--- | :---: | :---: | :---: | :---: |
| **SVM** | **0.9730** | **0.9775** | **0.9730** | **0.9730** |
| SVM (Tuned) | 0.9730 | 0.9775 | 0.9730 | 0.9730 |
| Logistic Regression | 0.9595 | 0.9688 | 0.9595 | 0.9606 |
| Random Forest (Tuned) | 0.9595 | 0.9607 | 0.9595 | 0.9595 |
| Random Forest | 0.9595 | 0.9607 | 0.9595 | 0.9595 |
| Decision Tree | 0.9595 | 0.9646 | 0.9595 | 0.9594 |
| Logistic Regression (Tuned) | 0.9459 | 0.9515 | 0.9459 | 0.9473 |
| Gradient Boosting | 0.9324 | 0.9333 | 0.9324 | 0.9309 |
| KNN | 0.9054 | 0.9193 | 0.9054 | 0.9081 |

**Best Performing Model:** **SVM** (Accuracy: `97.30%`, Weighted F1 Score: `0.9730`)

---

## Repository Contents

- `PRCP_1027_Skin_Disorder_Prediction_FINAL.ipynb` — Complete Jupyter Notebook containing EDA, preprocessing, model training, hyperparameter tuning, evaluation, feature importance, new patient prediction, and clinical recommendations.
- `dataset_35_dermatology.csv` — Dermatology dataset used for training and evaluation.
- `README.md` — Project documentation.

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/pradeepnalawade00/PRCP-1027-Skin-Disorder-Prediction-Using-Machine-Learning.git
   cd PRCP-1027-Skin-Disorder-Prediction-Using-Machine-Learning
   ```
2. Install dependencies (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`) and launch Jupyter Notebook:
   ```bash
   jupyter notebook PRCP_1027_Skin_Disorder_Prediction_FINAL.ipynb
   ```
