<h2>📌 Bank Customer Churn Prediction</h2>
📖 Project Overview

This project focuses on predicting customer churn for a bank using Machine Learning techniques. The goal is to identify customers who are likely to leave the bank (Exited = 1) based on various customer attributes.

Customer churn prediction helps businesses improve customer retention and reduce revenue loss.

<h3>📊 Dataset</h3>

Dataset: Customer-Churn-Records.csv

Contains customer demographic and account-related information.

Target Variable: Exited

0 → Customer Stayed

1 → Customer Left

<h3>🧹 Data Preprocessing</h3>

The following steps were performed:

Removed irrelevant columns:

RowNumber

CustomerId

Surname

Complain

Satisfaction Score

Card Type

Point Earned

Handled missing values

Applied One-Hot Encoding using pd.get_dummies()

Addressed class imbalance using SMOTE

Split data into training and testing sets (80-20 split)

<h3>🤖 Machine Learning Models Used</h3>

The following models were trained and evaluated:

Logistic Regression

Support Vector Classifier (SVC)

K-Nearest Neighbors (KNN)

Decision Tree Classifier

Random Forest Classifier

Gradient Boosting Classifier

<h3>📈 Model Evaluation</h3>

Models were evaluated using:

Accuracy Score

A comparison DataFrame was created to analyze performance of all models.

<h3>🛠️ Technologies & Libraries</h3>

Python

Pandas

NumPy

Seaborn

Scikit-learn

Imbalanced-learn (SMOTE)

<h3>🚀 How to Run This Project</h3>

Clone the repository

Install required libraries:

```bash
pip install pandas numpy scikit-learn seaborn imbalanced-learn
```

Run the Jupyter Notebook

<h3>🎯 Key Learnings</h3>

Handling imbalanced datasets using SMOTE

Feature engineering and encoding categorical variables

Comparing multiple classification algorithms

Model evaluation and performance comparison

<h3>📌 Future Improvements</h3>

Hyperparameter tuning

Cross-validation

Feature importance analysis

Deployment using Streamlit or Flask
