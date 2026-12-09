# Credit Risk Modeling

A machine learning project focused on analyzing borrower information and classifying credit risk using Python and Scikit-learn.

## Project Overview

This project explores customer financial attributes and demographic information to understand patterns associated with credit risk. It applies data preprocessing, exploratory data analysis and supervised machine learning to build a credit risk classification model.

## Dataset

- **Dataset:** German Credit Dataset
- **Records:** 1,000
- **Features:** 11 original data columns
- **Target Variable:** Risk

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. **Data Exploration:** Examined dataset structure, statistical summaries and relationships between borrower attributes and credit risk.
2. **Data Preprocessing:** Removed columns containing missing values, applied custom categorical encoding and standardized numerical features.
3. **Feature Engineering:** Created age-group categories for additional analysis.
4. **Model Training:** Used a stratified train-test split and trained a Support Vector Classifier (SVC).
5. **Hyperparameter Optimization:** Applied GridSearchCV and stratified cross-validation to identify suitable model parameters.
6. **Model Evaluation:** Evaluated model performance using training and testing accuracy.

## Machine Learning Model

**Support Vector Classifier (SVC)**

Hyperparameter tuning was performed using GridSearchCV, with the RBF kernel selected as the best-performing kernel in the notebook.

## Repository Structure

```text
credit-risk-modeling/
│
├── german-credit-analysis-a-risk-perspective.ipynb
└── README.md
```

## Purpose

The project demonstrates practical application of data analysis, preprocessing and machine learning techniques to a credit risk classification problem.

*This project is intended for educational purposes and is not designed for real-world lending decisions.*
