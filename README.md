# Customer Transaction Prediction Using Machine Learning

## Project Overview

This project focuses on predicting whether a bank customer will make a future transaction using machine learning classification algorithms.

The objective is to build and compare classification models using historical customer transaction data.

## Problem Statement

Predict whether a customer will make a transaction:

- 0 – Customer will not make a transaction.
- 1 – Customer will make a transaction.

## Dataset Information

- Total Records: 200,000
- Total Columns: 202
- Features: 200 anonymized numerical features
- Target Variable: `target`
- Missing Values: None
- Duplicate Records: None

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data loading
2. Basic data analysis
3. Missing value and duplicate checks
4. Target variable distribution analysis
5. Correlation analysis
6. Data preprocessing
7. Train-test splitting (80:20)
8. Feature scaling using StandardScaler
9. Model building and evaluation
10. Model comparison and selection

## Machine Learning Algorithms

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 91.31% |
| Decision Tree | 83.42% |
| Random Forest | 89.76% |

**Best Model by Accuracy:** Logistic Regression (91.31%).

## Evaluation Metrics

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Key Findings

- Logistic Regression achieved the highest overall accuracy.
- The dataset has an imbalanced target distribution.
- Identifying positive transaction cases remains challenging, as shown by the recall scores.
- Comparing multiple classification algorithms helped evaluate their performance.

## Challenges

- Working with 200 anonymized features.
- Understanding the business meaning of features was difficult.
- Handling an imbalanced target variable.
- Comparing model performance using multiple evaluation metrics.

## Conclusion

This project demonstrates the application of machine learning classification algorithms to predict customer transactions.

Among the three models, Logistic Regression achieved the highest accuracy of 91.31%. The evaluation also highlighted the importance of considering precision, recall and F1-score, particularly when working with imbalanced datasets.

## Project File

`CUSTOMER_TRANSACTION_PREDICTION (1).ipynb`

This notebook contains the complete project implementation.
