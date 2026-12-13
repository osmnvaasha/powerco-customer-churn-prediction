# PowerCo — Customer Churn Analysis & Prediction

## Project Overview

This project was completed as part of the BCG X Data Science Job Simulation on Forage.

The main objective is to investigate customer churn in the energy sector, evaluate price sensitivity as a potential churn driver, and develop a machine learning model to identify customers at risk of leaving.

## Business Problem

PowerCo is experiencing customer churn within its Small and Medium Enterprise (SME) division.

The project aims to answer the following questions:

- What factors are associated with customer churn?
- Is price sensitivity a major churn driver?
- Can machine learning identify customers at risk of leaving?
- How can analytical insights support customer retention strategies?

## Dataset Overview

- Total customers: 14,606
- Churned customers: 1,419
- Retained customers: 13,187
- Churn rate: 9.72%

## Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook

## Project Workflow

### 1. Exploratory Data Analysis (EDA)

- Data quality assessment
- Missing values and outlier analysis
- Customer behavior analysis
- Pricing and consumption analysis
- Statistical hypothesis testing
- Correlation analysis

### 2. Feature Engineering

- Historical price differences
- Consumption-related features
- Contract and tenure features
- Categorical variable encoding
- Correlation-based feature reduction

### 3. Machine Learning

A Random Forest classifier was developed and evaluated using several approaches:

- Baseline Random Forest
- Class weighting
- Random oversampling
- Classification threshold tuning
- Hyperparameter tuning

Model evaluation focused on precision, recall, F1-score, ROC-AUC, and Average Precision rather than accuracy alone.

## Key Findings

- The dataset exhibits significant class imbalance.
- Price-related variables show weak associations with customer churn.
- Customer churn is likely associated with multiple factors rather than pricing alone.
- Accuracy alone is insufficient for evaluating churn prediction models.
- Addressing class imbalance can improve minority-class detection.

## Business Recommendations

- Prioritize high-risk and high-value customers.
- Avoid blanket discount strategies.
- Explore targeted customer retention campaigns.
- Investigate additional factors associated with customer churn.
- Validate model performance before operational deployment.

## Project Structure

    powerco-customer-churn-prediction/
    ├── notebooks/
    │   ├── 01_EDA.ipynb
    │   ├── 02_Feature_Engineering.ipynb
    │   └── 03_Modeling.ipynb
    ├── reports/
    │   └── Executive_Summary.pdf
    ├── requirements.txt
    ├── .gitignore
    └── README.md

## Limitations

The modeling stage uses the prepared dataset provided by BCG rather than the independently engineered dataset.

Model configurations were compared using the same test dataset. Independent validation is required before deployment.

The analysis identifies statistical associations, not causal relationships.

## Acknowledgments

This project was developed as part of the BCG X Data Science Job Simulation on Forage for educational and professional development purposes.

## Author

Asha Osmanova

Computer Engineering Student | Data Science & Machine Learning

