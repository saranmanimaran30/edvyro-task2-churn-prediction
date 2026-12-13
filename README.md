# PageLeaf Subscription Churn Prediction (Task 2)

## Overview
Exploratory data analysis and baseline machine learning classification model built for the **EdVyro AI & Machine Learning Internship** using the `subscription-churn-sample.csv` dataset.

## Steps Performed
1. **Data Exploration & Visualization:** Checked missing values, calculated overall churn rate, and generated three exploratory plots (Churn Distribution, Tenure/Numeric feature vs Churn, and Region vs Churn).
2. **Preprocessing & Split:** Imputed numerical missing values with the median and categorical missing values with the mode, applied one-hot encoding, and split the dataset into 80% training and 20% test sets.
3. **Model Training & Evaluation:** Trained a Logistic Regression classifier and benchmarked it against a Dummy Baseline model (always predicting "Not Churned").

## Results Summary
| Metric | Baseline Model | Logistic Regression |
| :--- | :---: | :---: |
| **Accuracy** | 69.37% (0.6937) | **74.38% (0.7438)** |
| **Precision** | 0.0000 | **0.6000** |
| **Recall** | 0.0000 | **0.4898** |

## Files
- `Task2_Churn_Prediction.ipynb` — Complete Google Colab notebook with code, charts, and model evaluation outputs.
