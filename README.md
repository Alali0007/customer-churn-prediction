# Customer Churn Prediction Using Logistic Regression

## Project Overview
This project analyses customer behaviour and applies machine learning to predict customer churn. The objective is to identify customers at high risk of leaving and support data-driven retention strategies.

---

## Problem Statement
Customer churn directly impacts business revenue. By predicting which customers are likely to churn, organisations can take proactive actions to improve customer retention and reduce losses.

---

## Dataset
The dataset contains customer demographic, contract, billing, and service-related information, including:
- Tenure
- Monthly charges
- Contract type
- Churn status

The target variable is **Churn (Yes/No)**.

---

## Methodology
The project followed these steps:
1. Data exploration and cleaning
2. Exploratory Data Analysis (EDA) to identify churn drivers
3. Feature engineering and encoding of categorical variables
4. Logistic Regression model training
5. Model evaluation using accuracy and confusion matrix
6. Probability threshold tuning to reduce missed churners

---

## Key Insights
- Customers on month-to-month contracts have significantly higher churn rates.
- Shorter tenure is strongly associated with churn.
- Customers with higher monthly charges are more likely to churn.
- Accuracy alone was insufficient, so threshold tuning was applied to better align predictions with business goals.

---

## Model Performance
- Initial accuracy: ~79%
- Threshold tuning reduced missed churners significantly, improving the model’s practical usefulness despite increasing false positives.

---

## Business Recommendations
- Improve onboarding and engagement for early-tenure customers.
- Encourage customers to move from month-to-month to longer-term contracts.
- Actively engage customers identified as high risk through targeted retention strategies.

---

## Tools and Technologies
- Python
- pandas, numpy
- matplotlib
- scikit-learn
- VS Code

---

## How to View the Project
- View the final notebook: `notebooks/churn_model_final.ipynb`
- View the exported HTML version: `outputs/churn_model_final.html`

---

## Conclusion
This project demonstrates how machine learning can be used to predict customer churn and support business decision-making. By focusing on probability-based risk rather than binary predictions, the model aligns more closely with real-world retention strategies.
