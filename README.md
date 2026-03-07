# Loan Approval Prediction with Machine Learning

This project applies machine learning techniques to predict loan approval outcomes based on applicant financial data. The goal is to build a model that not only achieves high predictive performance but also supports real-world decision-making by minimizing financial risk.

## Project Overview

Financial institutions must balance risk and opportunity when evaluating loan applications. Approving high-risk applicants can lead to losses, while rejecting qualified applicants results in missed revenue. This project explores how machine learning can assist in making more accurate and cost-effective loan approval decisions.

The dataset includes financial and demographic features such as income, credit score, employment status, and debt levels. These variables are used to train classification models that predict whether a loan application should be approved.

## Key Steps

### Data Cleaning & Preparation:
Handled missing values, encoded categorical variables, and scaled numeric features to ensure the dataset was suitable for modeling.

### Feature Engineering:
Created additional financial indicators: income-to-loan ratio and debt-to-income ratio to better represent applicant risk profiles.

### Model Development:
Trained multiple classification models: Logistic Regression, Random Forest, and Gradient Boosting.

### Cross-Validation:
Used stratified k-fold cross-validation to evaluate model stability and ensure reliable performance across different subsets of the data.

### Hyperparameter Tuning:
Optimized the Random Forest model using RandomizedSearchCV to improve accuracy and generalization.

### Threshold Optimization:
Adjusted the classification threshold to minimize total financial cost by balancing false approvals and false rejections.

## Results

Ensemble models (Random Forest and Gradient Boosting) significantly outperformed Logistic Regression.

Both ensemble method models achieved strong ROC-AUC and accuracy scores.

Cross-validation confirmed that the model generalizes well and avoids overfitting.

Threshold optimization reduced total financial cost by identifying the optimal decision cutoff.

# Conclusion

The optimized ensemble method models provide reliable and practical solution for loan approval prediction. By combining strong predictive performance with business-oriented evaluation, the model supports more informed and cost-effective decision-making. This project demonstrates how machine learning can enhance financial risk assessment and improve lending strategies.
