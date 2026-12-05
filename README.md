# Smart-Manufacturing-Analytics-Predictive-Maintenance

## Project Overview

This project focuses on analysing manufacturing machine data and developing machine learning models to predict potential machine failures.

The objective is to demonstrate how data analytics and machine learning can support predictive maintenance, reduce unexpected downtime and improve data-driven manufacturing decisions.

## Business Problem

Unexpected machine failures can lead to production delays, increased maintenance costs and reduced operational efficiency.

This project explores how machine operating parameters can be analysed to identify failure patterns and predict potential machine failures before they occur.

## Dataset

**AI4I 2020 Predictive Maintenance Dataset**

Source: UCI Machine Learning Repository

https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

- 10,000 observations
- 14 original attributes
- Includes temperature, rotational speed, torque and tool wear measurements
- Synthetic dataset designed for predictive maintenance research

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- JupyterLab

## Project Workflow

1. Data loading and exploration
2. Data quality assessment
3. Exploratory Data Analysis (EDA)
4. Feature selection and preprocessing
5. Logistic Regression model development
6. Random Forest model development
7. Hyperparameter tuning using GridSearchCV
8. Model evaluation using confusion matrix, ROC-AUC and Precision-Recall analysis
9. Prediction threshold analysis
10. New machine failure prediction

## Key Results

| Metric | Result |
|---|---:|
| Random Forest ROC-AUC | 0.9721 |
| Average Precision | 0.7631 |
| Selected classification threshold | 0.40 |
| Failure detection recall | 75% |
| Failure detection precision | 61% |
| Failure detection F1-score | 0.67 |

## Machine Learning Model

Random Forest was selected as the preferred model based on its balance between precision and recall.

A threshold of 0.40 was explored to increase failure detection recall and reduce missed machine failures.

## Project Status

**Completed:** Python-based data analysis, machine learning model development, evaluation and prediction.

**Planned:** SQL database integration, production analytics and an interactive Power BI dashboard.

## Limitations

The dataset is synthetic and does not represent actual measurements from a specific manufacturing facility. The model's performance should therefore not be interpreted as a guarantee of real-world industrial performance.

## Author

M.Sc. in Scientific Instrumentation  
B.Tech in Mechanical Engineering
