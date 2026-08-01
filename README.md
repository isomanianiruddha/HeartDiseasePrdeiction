# Heart Disease Prediction using Machine Learning

## Overview
This project aims to predict the likelihood of heart disease in patients using machine learning techniques. It analyzes medical attributes such as age, cholesterol levels, blood pressure, chest pain type, and other health indicators to determine whether a person is at risk.

Dataset
* File: `heart.csv`
* Features include:
  * Age
  * Sex
  * Chest Pain Type
  * Resting Blood Pressure
  * Cholesterol
  * Fasting Blood Sugar
  * Rest ECG
  * Max Heart Rate
  * Exercise Induced Angina
  * Oldpeak
* Target Variable:
  * Presence of Heart Disease (0 = No, 1 = Yes)

Technologies Used
* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

Data Preprocessing
* Checked and handled missing values
* Encoded categorical variables
* Feature scaling (if applied)
* Train-test split (80:20)

Models Implemented
* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* KNN
* Naive Bayes
* SVM _SVC Classifier

Evaluation Metrics
* Accuracy Score

Results
* Models were compared based on accuracy and performance metrics
* Random Forest / (your best model) achieved the highest accuracy
* Demonstrates effectiveness of ML in medical prediction tasks

Key Insights
* Certain features like chest pain type and cholesterol significantly influence predictions
* Ensemble models perform better for complex datasets
* Proper preprocessing improves model performance

Conclusion
Machine learning models can effectively predict heart disease risk, assisting in early diagnosis and preventive healthcare. Choosing the right model and preprocessing steps plays a crucial role in achieving high accuracy.

Future Improvements
* Hyperparameter tuning
* Feature engineering
* Use advanced models like XGBoost
* Deploy using Flask / Streamlit


Author
**Aniruddha Somani**
