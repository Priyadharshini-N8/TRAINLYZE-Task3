# Customer Churn Prediction Using Random Forest

## Project Overview
This project focuses on predicting customer churn using Machine Learning. A Random Forest Classifier is developed to identify customers who are likely to leave a service based on their personal information, subscription details, and billing data.

## Objective
The main objective is to build a customer churn prediction system that helps businesses identify customers at risk of leaving and improve customer retention strategies.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest Classifier
- Gradio

## Dataset Description
The dataset contains customer information such as:

- Age
- Gender
- Tenure
- Monthly Charges
- Contract Type
- Internet Service
- Total Charges
- Tech Support
- Churn

## Project Workflow

1. Dataset Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Categorical Data Encoding
6. Train-Test Split
7. Random Forest Model Training
8. Model Evaluation
9. Feature Importance Analysis
10. Customer Churn Prediction
11. Gradio Interface Development

## Machine Learning Algorithm

**Random Forest Classifier**

The Random Forest algorithm uses multiple decision trees to generate predictions and combines their results to improve classification performance.

Model configuration:
- Number of Estimators: 100
- Random State: 42
- Bootstrap Sampling: Enabled
- Out-of-Bag Evaluation: Enabled

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Out-of-Bag Score

## Feature Importance

Feature importance analysis is performed to identify the customer attributes that contribute most to churn prediction.

## Gradio Interface

A simple interactive interface is developed using Gradio. Users can enter customer details and receive:

- Customer Churn Prediction
- Estimated Churn Probability

## Project Files

- `Customer_Churn_Prediction.ipynb` – Complete project notebook
- `customer_churn_data.csv` – Dataset
- `customer_churn_model.pkl` – Trained model
- `model_columns.pkl` – Model feature columns
- `model_evaluation_results.csv` – Evaluation results
- `requirements.txt` – Required Python libraries

## Conclusion

This project demonstrates how Random Forest classification can be used to predict customer churn. The system analyzes customer information, identifies important churn factors, and provides predictions through an interactive Gradio interface.

## Internship

**Organization:** TRAINLYZE Technologies  
**Program:** Machine Learning Internship  
**Task:** Task 3 – Advanced Supervised Ensemble Learning

## Author
Machine Learning Intern
