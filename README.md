Health Risk Prediction System

A full-stack healthcare prediction application that predicts the risk of Diabetes using Machine Learning.
The system provides users with a percentage-based prediction score and supports both:

Lab Test Based Prediction
General Health Questionnaire Based Prediction

The project includes:

🌐 Web Application built using Flask 

📱 Mobile Application for easy access on smartphones 

🤖 Machine Learning Model for diabetes prediction 

📊 Percentage risk analysis and result visualization 

Features

1. Lab Value Based Prediction

Users can enter medical test values such as:

Glucose Level

Blood Pressure

BMI

Insulin

Age

Skin Thickness

Pregnancies

Diabetes Pedigree Function

The model analyzes these lab values and predicts:

Whether the person is likely diabetic or not

Diabetes risk percentage score

2. General Health Questionnaire

Users can also predict diabetes risk without lab reports by answering simple questions such as:

Are you obese?

Do you experience frequent urination?

Do you feel excessive thirst?

Do you feel tired frequently?

Do you have a family history of diabetes?

Do you exercise regularly?

Based on these answers, the system provides a diabetes risk score.

Technologies Used

Frontend

HTML

CSS

JavaScript

Bootstrap

Backend

Python

Flask

Machine Learning

Scikit-learn

Pandas

NumPy

Database

SQLite / MySQL (based on implementation)

Mobile App

Flutter / React Native (update according to your app technology)

Machine Learning Model

The application uses Machine Learning algorithms to analyze user health data and predict diabetes risk.

Algorithms used:

Logistic Regression

Random Forest

Decision Tree

Support Vector Machine (SVM)

The trained model generates:

Prediction Result

Risk Probability Score

Health Risk Analysis

System Workflow

User opens the mobile or web application

Selects prediction method:

Lab Values

General Questions

User enters required details

Data is sent to Flask backend

ML model processes the data

Prediction result and percentage score are displayed

et
Avoid sugary foods and unhealthy habits
