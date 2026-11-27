# Telco Customer Churn Prediction

## Project Overview
Built a Machine Learning classification project to predict whether a telecommunications customer is likely to leave the company (churn) based on customer demographics, services, contract details, tenure, and billing information.

## Dataset
- Source: [Telco Customer Churn – Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- Records: 7,043 customers
- Features: 19 input features
- Target: Churn (Yes/No)

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature encoding and scaling
5. Train-test split
6. Training and evaluating multiple classification models
7. Hyperparameter tuning
8. Feature importance analysis
9. Model saving and prediction

## Models Explored
- Logistic Regression
- Balanced Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Tuned Random Forest Classifier
- Gradient Boosting Classifier

## Model Evaluation

The Tuned Random Forest achieved the following results:

| Metric | Score |
|---|---:|
| Accuracy | 76.15% |
| Churn Precision | 54% |
| Churn Recall | 75% |
| Churn F1-score | 63% |

It was selected for its balance between precision and recall among the models tested, with the highest churn F1-score.

## Model Saving
Used Joblib to save and reload the trained ML pipeline for future predictions.

## Key Learnings
- Data cleaning and preprocessing
- Handling class imbalance using class weights
- Comparing classification algorithms
- Understanding precision, recall, accuracy, and F1-score
- Feature importance analysis
- Saving and loading ML models

## Future Improvements
- Experiment with additional hyperparameter tuning
- Improve churn prediction performance
- Deploy the model using Streamlit or Flask
