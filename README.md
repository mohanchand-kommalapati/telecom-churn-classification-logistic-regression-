
# Telecom Churn Prediction using Logistic Regression

## Project Overview

Customer churn is a critical business problem in the telecom industry, as acquiring new customers is significantly more expensive than retaining existing ones.
This project focuses on predicting whether a telecom customer is likely to churn (leave the service) or remain active, using historical customer data and Logistic Regression.

The goal is to help businesses identify high-risk customers early and take proactive retention measures.

---

## Problem Statement

Using customer demographic, account, and service usage data, build a **classification model** to predict customer churn.

* Target Variable: `Churn` (Yes / No)
* Problem Type: Binary Classification
* Business Objective: Reduce customer churn by identifying customers with high churn probability

---

## Dataset Description

The dataset contains telecom customer information collected over a defined time period and includes:

* Customer demographics
* Account and billing details
* Service usage information

The dataset includes multiple predictor variables used to model customer churn behavior.

> Note: The dataset is used for educational and case-study purposes.

---

## Tools & Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib & Seaborn
* Scikit-learn
* Statsmodels
* Jupyter Notebook

---

## Machine Learning Approach

### 1. Data Understanding

* Reviewed customer attributes and churn labels
* Identified numerical and categorical features

### 2. Data Cleaning & Preprocessing

* Handled missing values
* Converted categorical variables using dummy encoding
* Scaled numerical features where required

### 3. Exploratory Data Analysis (EDA)

* Analyzed churn distribution
* Identified key churn drivers
* Visualized relationships between features and churn

### 4. Feature Selection

* Checked multicollinearity using Variance Inflation Factor (VIF)
* Selected statistically significant predictors using p-values

### 5. Model Building

* Built a Logistic Regression model
* Optimized features for interpretability and performance

### 6. Model Evaluation

* Accuracy
* Confusion Matrix
* Precision, Recall, and F1-Score
* ROC-AUC Curve

---

## Key Insights

* Customers on month-to-month contracts show higher churn rates
* Higher monthly charges increase churn probability
* Longer customer tenure significantly reduces churn risk
* Add-on services and bundled plans improve customer retention

---

## Model Performance

* Logistic Regression provided strong interpretability
* Balanced precision and recall for churn prediction
* ROC-AUC used to validate classification effectiveness
* Model outputs were translated into business-friendly insights

---

## Business Value

This project demonstrates how logistic regression can be effectively applied to a real-world business problem.
The model helps telecom companies:

* Identify high-risk customers
* Design targeted retention strategies
* Reduce revenue loss due to churn

---

Author

Mohan Chand Kommalapati

Aspiring Data Scientist | Machine Learning Enthusiast

