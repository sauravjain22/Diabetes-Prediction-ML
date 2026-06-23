# Diabetes Prediction using Machine Learning

## Project Overview

This project focuses on predicting whether a patient is likely to have diabetes using machine learning techniques. The prediction is based on several medical attributes such as glucose level, blood pressure, insulin level, BMI, age, and other health-related factors.

The main goal of this project was not only to build a prediction model but also to gain practical experience with the complete machine learning workflow. This included understanding the dataset, identifying data quality issues, performing data preprocessing, training multiple machine learning models, evaluating their performance, and generating predictions for new patient data.

Throughout the project, special attention was given to understanding why each preprocessing and modeling step was necessary rather than simply applying machine learning algorithms.



## Problem Statement

Early detection of diabetes can help individuals take preventive measures and seek medical attention sooner.
The objective of this project is to build a machine learning model that can predict the likelihood of diabetes using patient health data.


## Dataset Information

Dataset: Pima Indians Diabetes Dataset

Number of Records: 768

Number of Features: 8

Target Variable:

* 0 = No Diabetes
* 1 = Diabetes

Features Used:

* Pregnancies
* Glucose
* BloodPressure
* SkinThickness
* Insulin
* BMI
* DiabetesPedigreeFunction
* Age

Note: The dataset contains data from female patients only.


## Exploratory Data Analysis

The dataset was analyzed to understand feature distributions, missing values, and relationships between variables.

Key findings:

* Several medical features contained zero values that are medically unrealistic.
* Insulin and SkinThickness contained a large number of hidden missing values.
* Glucose was identified as one of the strongest indicators of diabetes.
* The dataset was moderately imbalanced with more non-diabetic patients than diabetic patients.


## Data Preprocessing

The following preprocessing steps were performed:

1. Loaded and explored the dataset.
2. Identified hidden missing values represented as zeros.
3. Replaced invalid zeros with NaN values.
4. Applied median imputation to handle missing data.
5. Split the dataset into training and testing sets.
6. Standardized features using StandardScaler.

## Machine Learning Models

### Logistic Regression

Used as the baseline model for diabetes prediction.

Results:

* Accuracy: 75.3%
* Precision (Diabetes): 67%
* Recall (Diabetes): 62%
* F1 Score (Diabetes): 64%

### Random Forest Classifier

A Random Forest model was trained for comparison.

Results:

* Accuracy: 73.4%

Logistic Regression achieved better performance on this dataset and was selected as the final model.


## Feature Importance

The most influential features identified by the model were:

1. Glucose
2. BMI
3. Age
4. DiabetesPedigreeFunction

These findings are consistent with known diabetes risk factors.


## Model Deployment Preparation

The trained model and scaler were saved using Joblib:

* diabetes_model.pkl
* scaler.pkl

A prediction function was also created to classify new patient records and provide confidence scores.


## Technologies Used

* Python 3.13.9 (Anaconda)
* Pandas
* NumPy
* Matplotlib
* Scikit-Learn
* Joblib
* Jupyter Notebook


## Future Improvements

* Build a Streamlit web application for interactive predictions.
* Experiment with advanced machine learning algorithms.
* Perform hyperparameter tuning.
* Evaluate the model on larger and more diverse datasets.

## Conclusion

This project provided hands-on experience with an end-to-end machine learning workflow. During the analysis, hidden missing values were identified and handled appropriately, followed by data preprocessing, feature scaling, model training, and performance evaluation.

Two machine learning models were compared: Logistic Regression and Random Forest. Logistic Regression achieved the best overall performance on the dataset and was selected as the final model.

One of the most interesting findings from this project was the importance of glucose level, BMI, and age in predicting diabetes risk. The project also highlighted how data quality and preprocessing decisions can significantly influence model performance.

Overall, this project strengthened my understanding of machine learning fundamentals and provided practical experience in building, evaluating, and deploying predictive models.

