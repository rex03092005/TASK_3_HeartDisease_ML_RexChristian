# Task-2-Heart-Disease-Prediction-ML

## 📌 Project Overview

**Task-2-Heart-Disease-Prediction-ML** is a Machine Learning project that predicts the likelihood of heart disease using patient health data. The project demonstrates a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, hyperparameter tuning, and model saving.

The objective is to build an accurate predictive model that can assist in identifying individuals who may be at risk of heart disease based on various medical attributes.

---

## 🎯 Objectives

* Analyze the Heart Disease dataset.
* Perform Exploratory Data Analysis (EDA).
* Apply feature engineering techniques.
* Train and compare multiple Machine Learning models.
* Optimize the best-performing model using GridSearchCV.
* Evaluate model performance using classification metrics.
* Save the trained model for future predictions.

---

## 🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib

---
## 📊 Project Workflow

### 1. Data Collection

* Load the Heart Disease dataset.
* Inspect dataset structure and features.

### 2. Data Preprocessing

* Handle missing values (if any).
* Encode categorical variables.
* Standardize numerical features.
* Split data into training and testing sets.

### 3. Exploratory Data Analysis (EDA)

* Visualize feature distributions.
* Analyze class distribution.
* Generate correlation heatmaps.
* Identify relationships between variables.

### 4. Feature Engineering

* Create additional meaningful features.
* Prepare data for machine learning models.

### 5. Model Development

The following classification algorithms are implemented:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Support Vector Machine (SVM)

### 6. Hyperparameter Tuning

* Optimize the Random Forest model using **GridSearchCV**.

### 7. Model Evaluation

Models are evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* ROC Curve
* ROC-AUC Score

### 8. Model Saving

The trained model and scaler are saved using Joblib for future predictions.

---

## 📈 Machine Learning Pipeline

```text
Dataset
   │
   ▼
Data Preprocessing
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Feature Engineering
   │
   ▼
Feature Scaling
   │
   ▼
Train-Test Split
   │
   ▼
Model Training
   │
   ▼
Model Evaluation
   │
   ▼
Hyperparameter Tuning
   │
   ▼
Save Best Model
```

---

## 🚀 Key Features

* Complete Machine Learning workflow
* Exploratory Data Analysis (EDA)
* Data preprocessing and feature engineering
* Multiple classification algorithms
* Hyperparameter optimization
* Performance comparison
* Model serialization using Joblib

---

## 📚 Learning Outcomes

This project demonstrates practical knowledge of:

* Data preprocessing
* Exploratory Data Analysis
* Feature Engineering
* Machine Learning classification algorithms
* Model evaluation techniques
* Hyperparameter tuning
* Building an end-to-end Machine Learning pipeline

---

## 🔮 Future Enhancements

* Develop a web application using Flask or FastAPI.
* Deploy the trained model to the cloud.
* Integrate real-time patient data for prediction.
* Explore advanced ensemble and deep learning techniques.
* Improve prediction accuracy through additional feature engineering.

---
