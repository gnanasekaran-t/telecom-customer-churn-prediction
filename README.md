# telecom-customer-churn-prediction
Telecom Customer Churn Prediction using Python and Machine Learning | EDA, model comparison, XGBoost, and customer retention insights.

# AlphaCom – Telecom Customer Churn Prediction

## Project Overview

Customer churn is a major challenge for telecom companies because losing existing customers can affect revenue and business growth.

This project focuses on analyzing customer behavior and developing machine learning models to predict customers who are likely to leave a telecom service. It also identifies important churn factors and provides business recommendations to support customer retention.

## Business Objective

- Understand customer churn patterns and behavior.
- Identify the factors associated with customer churn.
- Build and compare machine learning classification models.
- Identify high-risk customers using predictive modeling.
- Recommend strategies to improve customer retention.

## Dataset Overview

- Raw records: 12,055
- Records after duplicate removal: 12,028
- Original columns: 20
- Target variable: Churn (Yes/No)
- Training records: 9,622
- Testing records: 2,406

The dataset includes customer information such as tenure, monthly charges, contract type, payment method, internet service and additional services.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SciPy
- Jupyter Notebook

## Project Workflow

1. **Data Understanding:** Examined the dataset structure, data types and statistical summaries.
2. **Data Cleaning:** Removed duplicate records and handled invalid and inconsistent values.
3. **Exploratory Data Analysis:** Analyzed customer churn patterns and relationships between customer attributes and churn.
4. **Data Preprocessing:** Prepared numerical and categorical features for machine learning.
5. **Model Building:** Developed and compared multiple classification algorithms.
6. **Hyperparameter Tuning:** Used cross-validation and hyperparameter search to improve model performance.
7. **Model Evaluation:** Evaluated models using recall, precision, F1-score and ROC-AUC.
8. **Business Recommendations:** Converted analytical findings into customer-retention strategies.

## Machine Learning Models

The following models were evaluated:

- Logistic Regression (Baseline)
- Decision Tree
- Bagging Classifier
- Random Forest
- AdaBoost
- Gradient Boosting
- XGBoost

The tuned XGBoost model was selected based on its performance and the business objective of identifying customers likely to churn.

## Final Model Performance

The final tuned XGBoost model was evaluated on 2,406 unseen test records.

| Evaluation Metric | Result |
|---|---:|
| Recall | 84.2% |
| Precision | 52.1% |
| F1-Score | 64.4% |
| ROC-AUC | 85.2% |

The classification threshold was set to 0.432 to prioritize identifying customers likely to churn.

The model identified 572 out of 679 actual churners in the test dataset.

## Key Business Insights

- Month-to-month contract customers showed a higher churn rate than customers with longer contracts.
- Customers paying through electronic checks showed higher churn.
- Fiber-optic internet customers had a relatively high churn rate.
- Customers in their first year showed greater churn risk.
- Technical support and online security services were associated with lower churn.

## Business Recommendations

Based on the analysis, the following actions are recommended:

1. Encourage month-to-month customers to move to one-year or two-year contracts.
2. Promote automatic payment methods among electronic-check customers.
3. Investigate fiber-optic service quality, pricing and customer experience.
4. Offer technical support and online security packages to at-risk customers.
5. Introduce an onboarding and engagement programme for new customers.
6. Use churn predictions to prioritize customer-retention activities.

These recommendations should be tested through controlled business pilots before full implementation.

## Conclusion

This project demonstrates how data analysis and machine learning can help identify customer churn patterns and support data-driven retention strategies.

The final XGBoost model achieved 84.2% recall and 85.2% ROC-AUC on unseen test data. The analysis also identified important customer groups and business factors that can help telecom companies plan targeted retention activities.

## Author

**Gnanasekaran T**

- GitHub: https://github.com/gnanasekaran-t
- LinkedIn: https://www.linkedin.com/in/gnanasekaran-t-5a458a39b/
