# Heart Failure Mortality Prediction Model

## Project Overview

This project explores the application of supervised machine learning to predict mortality among patients diagnosed with heart failure using clinical and demographic data. Four binary classification algorithms are implemented and compared to evaluate their predictive performance and identify clinically relevant relationships.

## Dataset

The Heart Failure Clinical Records dataset contains:

- 299 patient records
- 13 columns
- 12 potential input features
- 1 target variable (`DEATH_EVENT`)

Clinical features include age, ejection fraction, serum creatinine, serum sodium, platelet count, and pre-existing medical conditions.

## Methodology

- Dataset exploration and descriptive statistics
- Data quality assessment and preprocessing
- Exploratory data analysis (EDA)
- Correlation analysis and feature visualization
- Stratified 80:20 training and testing split
- Feature standardization using StandardScaler
- Supervised machine learning