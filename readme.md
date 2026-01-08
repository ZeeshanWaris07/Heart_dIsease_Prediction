# Heart Disease Risk Prediction

## 📌 Task Objective
The objective of this project is to build a machine learning model that predicts whether a person is at risk of heart disease based on clinical and demographic health data. The goal is to demonstrate a complete ML workflow including data cleaning, exploratory data analysis (EDA), model training, evaluation, and interpretation of results.

## 📊 Dataset Used
- **Dataset:** Heart Disease Dataset (UCI)
- **Source:** Kaggle
- **Description:** The dataset contains patient health attributes such as age, sex, chest pain type, blood pressure, cholesterol level, fasting blood sugar, maximum heart rate, and other medically relevant features.
- **Target Variable:** `target` (1 = presence of heart disease, 0 = absence)

## 🧹 Data Preprocessing & EDA
- Checked for missing values and handled them appropriately.
- Separated numerical and categorical features.
- Scaled continuous numerical features using standardization.
- Performed EDA using statistical summaries and visualizations to understand feature distributions and relationships with the target variable.
- Identified trends such as higher heart disease risk associated with age, chest pain type, and exercise-induced angina.

## 🤖 Model Applied
- **Model:** Logistic Regression
- **Reason for Selection:** Logistic Regression is well-suited for binary classification problems, interpretable, and commonly used in medical risk prediction tasks.
- The model was trained on the processed dataset after feature scaling.

## 📈 Evaluation Metrics
The model was evaluated using the following metrics:
- **Accuracy:** Measures overall correctness of predictions.
- **Confusion Matrix:** Shows true positives, true negatives, false positives, and false negatives.
- **ROC Curve & AUC:** Evaluates the model’s ability to distinguish between patients with and without heart disease.

## 🔑 Key Results & Findings
- The Logistic Regression model achieved good classification accuracy on the test data.
- ROC-AUC score indicated strong discriminative performance.
- Features such as **chest pain type**, **maximum heart rate achieved**, **exercise-induced angina**, and **age** had the most significant impact on predictions.
- The results suggest that Logistic Regression can be an effective and interpretable baseline model for heart disease risk prediction.

## ✅ Conclusion
This project demonstrates an end-to-end machine learning pipeline for heart disease prediction. With proper preprocessing and evaluation, Logistic Regression provides reliable performance and meaningful insights into the factors influencing heart disease risk.

