# 🚀 Customer Churn Prediction Analysis (EDA + ML-Ready Dataset)

## 📌 Project Overview

This project focuses on analyzing customer churn behavior and identifying the key factors that drive customers to leave a service. The goal is to uncover actionable insights and prepare a high-quality, machine-learning-ready dataset for predictive modeling.

The analysis is based on customer demographics, service usage patterns, contract details and billing information to understand churn trends and improve retention strategies.

---

## 🎯 Objectives

* To analyze churn drivers through Exploratory Data Analysis (EDA)

* To identify features that strongly impact customer retention

* To clean, transform, and prepare a dataset for machine learning models

* To create an ML-ready dataset with encoded and scaled features

* To generate business-focused insights for retention improvement

---

## 🧼 1. Data Cleaning

* Converted numerical fields stored as strings into valid numerical format

* Handled missing values using appropriate strategies

* Removed duplicate and irrelevant columns

* Checked and treated inconsistencies in categorical data

* Prepared the dataset for exploratory and statistical analysis

---

## 🔍 2. Exploratory Data Analysis (EDA)

EDA was performed to understand customer behavior and churn patterns through:

* Churn distribution analysis

* Contract type vs churn relationship

* Monthly charges vs churn

* Tenure-based churn trends

* Service usage comparisons (Internet, Phone, Payment Methods)

* Visual analysis using histograms, boxplots, and countplots

---

## 🛠 3. Feature Engineering

To prepare data for ML:

* Categorical variables encoded using One-Hot Encoding

* Numerical features standardized using scaling

* Target variable converted into binary format

* Feature selection based on business relevance

* Final transformed dataset prepared for modeling

---

## ⚙️ 4. ML-Ready Dataset

The cleaned and transformed dataset was exported for predictive modeling.

Generated output file:

```
ml_ready_churn_data.csv
```

This dataset is suitable for:

* Logistic Regression

* Random Forest

* XGBoost

* Neural Networks

---

## 📊 5. Baseline Model (Optional)

A baseline classification model was trained using Logistic Regression to demonstrate:

* Model training & testing process

* Performance evaluation using accuracy, precision, recall and F1-score

* Interpretability of churn-driving factors

---

## 🔍 6. Key Insights

The analysis revealed:

* Month-to-month customers churn more frequently

* Higher monthly charges increase churn risk

* Long-tenure customers are more loyal

* Customers with paperless billing show higher churn

* Customers with family plans tend to retain longer

---

## 🧩 7. Technologies Used

* Python

* Pandas & NumPy

* Matplotlib & Seaborn

* Scikit-Learn

* Jupyter Notebook




