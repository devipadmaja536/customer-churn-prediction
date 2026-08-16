# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to churn based on customer demographics, service usage, contract information, and billing details.

The project includes data preprocessing, exploratory data analysis, feature engineering, model training, hyperparameter tuning using GridSearchCV, model evaluation, and a Streamlit application for real-time churn prediction.

## Project Overview

Customer churn is an important business problem for subscription-based companies. Identifying customers who are likely to leave allows businesses to take proactive retention actions.

This project builds a classification model to predict customer churn using the Telco Customer Churn dataset.

### Objective

The main objective is to:

* Analyze customer characteristics and service usage.
* Identify patterns associated with customer churn.
* Build a machine learning model to predict churn.
* Compare classification models and evaluate their performance.
* Tune the Random Forest model using GridSearchCV.
* Deploy the trained model using Streamlit.

## Tech Stack

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Scikit-learn**
* **Joblib**
* **Streamlit**
* **Jupyter Notebook**
* **Git & GitHub**

## Dataset

The project uses a Telco Customer Churn dataset containing customer information related to demographics, services, contracts, and billing.

Important features include:

### Numerical Features

* `Tenure Months`
* `Monthly Charges`
* `Total Charges`

### Categorical Features

* `Gender`
* `Senior Citizen`
* `Partner`
* `Dependents`
* `Phone Service`
* `Multiple Lines`
* `Internet Service`
* `Online Security`
* `Online Backup`
* `Device Protection`
* `Tech Support`
* `Streaming TV`
* `Streaming Movies`
* `Contract`
* `Paperless Billing`
* `Payment Method`

### Target Variable

* `Churn Value`

`Churn Value` represents whether the customer churned.

## Project Workflow

```text
Dataset
   ↓
Data Understanding
   ↓
Data Cleaning
   ↓
Exploratory Data Analysis
   ↓
Feature Preparation
   ↓
Train-Test Split
   ↓
Data Preprocessing
   ↓
Model Training
   ↓
Model Evaluation
   ↓
GridSearchCV
   ↓
Best Random Forest Model
   ↓
Model Serialization with Joblib
   ↓
Streamlit Deployment
```

## Data Preprocessing

The dataset was inspected for missing values, data types, and inconsistencies.

The `Total Charges` feature contained missing values, which were handled during preprocessing.

The features were separated into numerical and categorical columns.

### Numerical Features

Numerical features were processed using appropriate numerical preprocessing.

### Categorical Features

Categorical features were converted into numerical representations using **OneHotEncoder**.

The preprocessing and machine learning steps were combined into a Scikit-learn pipeline so that the same transformations are automatically applied during prediction.

This also helps prevent inconsistencies between training and deployment data.

## Exploratory Data Analysis

Exploratory analysis was performed to understand customer behavior and identify patterns associated with churn.

The analysis focused on areas such as:

* Customer tenure
* Monthly charges
* Total charges
* Contract type
* Internet service
* Payment method
* Customer demographics
* Service subscriptions
* Churn behavior

These analyses helped understand which customer characteristics were associated with higher churn.

## Machine Learning Models

The project experimented with classification models including:

* Logistic Regression
* Random Forest
* XGBoost

The models were evaluated using multiple classification metrics rather than relying only on accuracy.

### Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC

## Random Forest Model

Random Forest was selected as the final model for deployment.

Hyperparameter tuning was performed using **GridSearchCV** to find a better-performing combination of model parameters.

### Best Parameters

```text
n_estimators = 300
max_depth = 10
min_samples_split = 5
min_samples_leaf = 2
```

The best GridSearchCV cross-validation score was approximately:

```text
0.8612
```

### Test Set Performance

The tuned Random Forest model achieved approximately:

| Metric    |  Score |
| --------- | -----: |
| Accuracy  | 77.86% |
| Precision | 57.38% |
| Recall    | 64.44% |
| F1 Score  | 60.71% |
| ROC-AUC   | 83.19% |

The ROC-AUC score indicates that the model has good ability to distinguish between customers who churn and customers who do not churn.

## Model Deployment

The trained Random Forest pipeline was saved using **Joblib**.

```python
import joblib

joblib.dump(model, "models/churn_model.pkl")
```

The saved model contains the preprocessing and prediction pipeline required for inference.

This allows the Streamlit application to load the trained model and make predictions on new customer information.

## Streamlit Application

A Streamlit application was created to provide a simple interface for predicting customer churn.

The application allows users to enter customer information such as:

* Gender
* Senior Citizen status
* Partner status
* Dependents
* Tenure
* Monthly Charges
* Total Charges
* Internet Service
* Contract
* Payment Method
* Other subscribed services

The application then sends the entered information through the trained preprocessing and Random Forest pipeline.

The result is displayed as either:

```text
Customer is likely to churn
```

or

```text
Customer is unlikely to churn
```

## Project Structure

```text
CustomerChurnPrediction/
│
├── app/
│   └── app.py
│
├── models/
│   └── churn_model.pkl
│
├── notebooks/
│   ├── data_understanding.ipynb
│   └── modelTraining.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

The dataset and virtual environment are intentionally excluded from the GitHub repository.

## How to Run the Project Locally

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/customer-churn-prediction.git
```

Move into the project directory:

```bash
cd customer-churn-prediction
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

### 3. Activate the Virtual Environment

On Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Streamlit Application

```bash
streamlit run app/app.py
```

The application will open in your browser.

## Key Learning Outcomes

Through this project, I gained practical experience in:

* Data cleaning and preprocessing
* Exploratory Data Analysis
* Handling numerical and categorical features
* One-hot encoding
* Building Scikit-learn pipelines
* Classification algorithms
* Random Forest
* Hyperparameter tuning with GridSearchCV
* Model evaluation
* Precision, Recall, F1 and ROC-AUC analysis
* Model serialization using Joblib
* Building a Streamlit ML application
* Git and GitHub project management

## Future Improvements

Possible future improvements include:

* Improving model performance through additional feature engineering.
* Experimenting with additional classification algorithms.
* Adding customer-level churn probability to the Streamlit application.
* Adding interactive visualizations to the application.
* Deploying the Streamlit application online.

## Conclusion

This project demonstrates an end-to-end machine learning workflow, starting from customer data analysis and preprocessing to model development, hyperparameter tuning, model evaluation, and deployment through a Streamlit application.

The project provides a practical example of how machine learning can be used to identify customers who are at higher risk of churn and support proactive customer retention strategies.
