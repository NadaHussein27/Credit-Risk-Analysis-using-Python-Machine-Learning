Credit Risk Analysis using Python & Machine Learning
📌 Project Overview

This project focuses on analyzing credit risk and predicting the likelihood of loan default using Python and Machine Learning techniques.
The goal is to help financial institutions make data-driven lending decisions by identifying key factors that influence borrower risk.

The project was developed as part of the NTI Data Analysis & Machine Learning Program.

-Objectives

Understand customer financial behavior through exploratory data analysis (EDA)

Clean and preprocess real-world financial data

Handle missing values and outliers using advanced techniques

Build and evaluate machine learning models to predict loan default

Extract actionable business insights from model results

- Dataset Description

The dataset contains 32,581 records with borrower and loan information, including:

Demographics (age, income, employment length)

Loan details (amount, interest rate, loan purpose, loan grade)

Credit history indicators

Loan status (default / non-default)

The data required extensive cleaning due to missing values, categorical variables, and outliers.

-Data Cleaning & Preprocessing

Handled missing values using Machine Learning-based imputation (Random Forest Regressor)

Encoded categorical variables using Label Encoding & One-Hot Encoding

Detected outliers using the IQR method

Applied log transformation to reduce skewness in numerical features

Removed duplicate records

-Exploratory Data Analysis (EDA)

Income and loan amount distributions

Loan intent and loan grade analysis

Credit history length vs default behavior

Loan-to-income ratio impact on default

Correlation heatmap to identify key relationships

- Machine Learning Models

Logistic Regression

Random Forest Classifier

Model Highlights:

Evaluated model performance using accuracy and feature importance

Identified top predictors of default risk:

Loan-to-income ratio

Interest rate

Loan grade

Income level

Employment length

- Key Insights

A higher loan-to-income ratio significantly increases default risk

Income alone is not a strong predictor unless combined with other features

Borrowers with longer and stronger credit histories tend to be less risky

Loan purpose and loan grade play an important role in risk assessment

- Tech Stack

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebook
