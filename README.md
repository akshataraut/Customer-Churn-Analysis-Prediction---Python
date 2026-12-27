# 📊 Customer Churn Analysis & Prediction using Python

## 📌 Project Overview

Customer Churn occurs when a customer stops using a company's services. It can lead to revenue loss and affect business growth.

The main objective of this project is to analyze customer behavior and predict whether a customer will leave the company or continue using its services.

In this project, I used Python and Machine Learning techniques to analyze customer churn patterns and build a prediction model using Random Forest Classifier.

## 🎯 Project Objectives

- Analyze customer churn patterns.
- Understand customer behavior.
- Perform data cleaning and preprocessing.
- Visualize customer churn distribution.
- Build a Machine Learning model to predict customer churn.
- Evaluate model performance.

## 🛠️ Tools & Technologies Used

| Tools | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development Environment |

## 📂 Dataset Description

**Dataset:** Telco Customer Churn Dataset

The dataset contains customer information such as:

- Customer ID
- Gender
- Senior Citizen
- Partner
- Dependents
- Tenure
- Internet Service
- Contract
- Payment Method
- Monthly Charges
- Total Charges
- Churn Status

**Target Variable:** Churn

- Yes – Customer left the company.
- No – Customer stayed with the company.

## 🔍 Project Workflow

### 1. Data Loading
- Imported Python libraries.
- Loaded the Telco Customer Churn CSV dataset using Pandas.
- Checked the first five rows using `head()`.

### 2. Data Understanding
- Checked dataset structure.
- Identified missing values.
- Used descriptive statistics to understand numerical columns.
- Analyzed customer churn distribution.

### 3. Data Preprocessing
- Converted TotalCharges into numeric format.
- Handled missing values using median.
- Converted categorical variables into numerical values using Label Encoding.
- Separated independent and dependent variables.
- Split data into training and testing sets.
- Applied StandardScaler for feature scaling.

### 4. Exploratory Data Analysis (EDA)
- Analyzed customer churn distribution.
- Visualized customer churn using Seaborn.
- Used graphs to understand customer behavior and patterns.

### 5. Model Building

**Algorithm Used: Random Forest Classifier**

- Imported Random Forest Classifier from Scikit-learn.
- Trained the model using training data.
- Predicted customer churn using testing data.

### 6. Model Evaluation

Evaluated model performance using:

- Accuracy Score
- Confusion Matrix
- Prediction Results

## 📊 Model Results

**Model Used:** Random Forest Classifier

**Model Accuracy:** 78%

The model achieved 78% accuracy on the test dataset.

### Confusion Matrix Results

| Prediction Result | Count |
|---|---:|
| Correctly Predicted No Churn | 924 |
| Correctly Predicted Churn | 181 |
| Incorrectly Predicted Churn | 117 |
| Missed Churn Customers | 187 |

## 📝 Conclusion

- Analyzed customer data to understand churn behavior.
- Performed data cleaning and preprocessing.
- Used data visualization to understand customer churn patterns.
- Built a Random Forest Classification model.
- Achieved 78% model accuracy.
- Identified correctly and incorrectly predicted churn customers.

This project helped me improve my practical knowledge of Python, Data Analysis, Data Visualization, and Machine Learning.

---
⭐ If you find this project useful, feel free to explore and learn from it!
