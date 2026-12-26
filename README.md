# Customer Churn Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning classification algorithms to predict whether a telecommunications customer is likely to leave the service (churn).

The objective is to analyze customer information, identify important churn-related patterns, and compare different classification models.

## Problem Statement
Customer churn is a major challenge for telecommunications companies. Predicting potential customer churn can help businesses understand customer behaviour and make better retention decisions.

## Dataset
- Dataset: IBM Telco Customer Churn
- Source: [Kaggle – Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Records after cleaning: 7,032
- Features: Customer demographics, services, contract details and billing information.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow
1. Data collection and loading
2. Data exploration and analysis
3. Data cleaning and preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature encoding
6. Train-test splitting
7. Model training
8. Model evaluation and comparison
9. Feature importance analysis

## Machine Learning Models

Two classification algorithms were implemented:

- Logistic Regression
- Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 80.38% | 77.40% |
| Churn Recall | 57.5% | 74.6% |

### Performance Analysis
- Logistic Regression achieved higher overall accuracy.
- Random Forest achieved higher recall for the churn class.
- Random Forest identified a larger proportion of actual churn customers in the test set.

## Important Features

The Random Forest model identified these top three features:

| Feature | Importance |
|---|---:|
| Tenure | 0.173002 |
| TotalCharges | 0.144455 |
| MonthlyCharges | 0.107390 |

These values represent relative feature importance within the trained model.

## Key Learnings
- Data cleaning and preprocessing
- Exploratory Data Analysis
- Feature engineering and encoding
- Classification algorithms
- Model evaluation
- Comparing machine learning models
- Interpreting feature importance

## Project Conclusion
This project demonstrates how Machine Learning can be applied to customer churn prediction.

Logistic Regression achieved better accuracy, while Random Forest achieved better churn recall. The results show the importance of selecting evaluation metrics based on the business objective.

## Author
GitHub: [mkrreddy06](https://github.com/mkrreddy06)

**Project Type:** Beginner Machine Learning Portfolio Project
