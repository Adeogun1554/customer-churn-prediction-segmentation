# Customer Churn Prediction and Segmentation

## Project Overview

Customer churn is a major business challenge in the telecommunications industry. This project uses data mining and machine learning techniques to identify customers likely to leave, understand churn patterns, and develop customer retention recommendations.

The analysis combines supervised classification and unsupervised clustering using 7,043 customer records.

## Project Objectives

- Identify customer characteristics associated with churn.
- Predict customer churn using machine learning models.
- Evaluate model performance before and after hyperparameter tuning.
- Identify meaningful customer segments using K-Means clustering.
- Develop data-driven customer retention strategies.

## Dataset

IBM Telco Customer Churn Dataset

- 7,043 customer records
- 21 original attributes
- 5,174 retained customers
- 1,869 churned customers
- Overall churn rate: 26.54%

[Dataset on Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Technologies and Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Google Colab
- Jupyter Notebook

## Methodology

1. Data cleaning and preprocessing
2. Exploratory data analysis
3. Chi-square hypothesis testing
4. Feature encoding and standardization
5. Logistic Regression
6. Random Forest classification
7. Hyperparameter tuning using GridSearchCV
8. Five-fold stratified cross-validation
9. Model performance evaluation
10. K-Means customer segmentation

## Key Results

| Metric | Baseline Logistic Regression | Tuned Logistic Regression |
|---|---:|---:|
| Accuracy | 80.55% | 73.81% |
| Recall | 55.88% | 78.34% |

Hyperparameter tuning improved churn recall by 22.46 percentage points, allowing the model to identify more customers at risk of leaving.

K-Means clustering identified four customer segments, with the highest-risk segment recording an observed churn rate of 48.24%.

## Business Insights

- Month-to-month customers showed higher churn rates than customers with longer contracts.
- Customer tenure and billing characteristics provided useful insights into churn patterns.
- Recall is particularly important when missing an at-risk customer could result in lost revenue.
- Customer segmentation can support targeted retention campaigns and personalized offers.

## How to Run the Project

1. Download the Telco Customer Churn dataset from Kaggle as a ZIP file.
2. Open the project notebook in Google Colab.
3. Run the notebook cells sequentially.
4. Upload the dataset ZIP file when prompted.
5. Review the visualizations, model evaluations, and customer segmentation results.

## Project Notebook

[View the complete Python implementation](CSC6740_Customer_Churn_Project_Cleaned.ipynb)

## Limitations

The analysis uses historical sample data. Observed relationships do not establish causation, and model performance may differ when applied to new customer populations.

## Author

**Emmanuel A. Adeogun**

M.S. Data Science and Analytics  
Big Data and Machine Learning  
Georgia State University

[GitHub Profile](https://github.com/Adeogun1554)

## Academic Context

Graduate Data Mining Project — CSC 6740, Fall 2026.
