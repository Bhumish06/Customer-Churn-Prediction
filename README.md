# Customer Churn Prediction and Analytics

## Project Overview

This project predicts customer churn using Machine Learning and provides business insights through SQL analysis and Power BI dashboards.

The objective is to identify customers likely to leave the company and help businesses take proactive retention actions.

## Project Highlights

- Performed SQL-based data cleaning and transformation
- Conducted exploratory data analysis on customer churn data
- Built a Random Forest classification model
- Generated churn predictions for new customers
- Created an interactive Power BI dashboard
- Delivered business insights for customer retention

---

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-Learn
- SQL Server
- Power BI
- Excel

---

## Project Workflow

### 1. Data Extraction

Customer data is imported from SQL Server and Excel sources.

### 2. Data Cleaning

Missing values are handled using SQL transformations.

Examples:

- Missing Value Deal → "None"
- Missing Internet Type → "None"
- Missing Security Features → "No"

### 3. Exploratory Data Analysis

Performed using SQL queries:

- Gender Distribution
- Contract Distribution
- Customer Status Analysis
- State-wise Analysis
- Null Value Checks

### 4. Feature Engineering

Categorical variables are encoded using Label Encoding.

Examples:

- Gender
- Contract Type
- Payment Method
- Internet Service

### 5. Model Building

Random Forest Classifier is used for churn prediction.

```python
RandomForestClassifier(
    n_estimators=100,
    random_state=42
)
```

### 6. Model Evaluation

Performance is evaluated using:

- Confusion Matrix
- Classification Report
- Feature Importance

### 7. Churn Prediction

The model predicts churn probability for newly joined customers.

Predicted churn customers are exported to:

```text
Prediction.csv
```

### 8. Power BI Dashboard

Interactive dashboards are created to monitor:

- Churn Rate
- Revenue Impact
- Customer Segmentation
- State-wise Churn Analysis
- Contract Type Analysis

---

## Machine Learning Pipeline

### Data Preprocessing

- Removed unnecessary columns
- Label Encoding
- Train-Test Split

### Model

Random Forest Classifier

### Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1 Score

---

## Key Features

✔ SQL Data Cleaning

✔ Exploratory Data Analysis

✔ Feature Engineering

✔ Random Forest Model

✔ Customer Churn Prediction

✔ Power BI Dashboard

✔ Business Insights

---

## Business Value

This solution helps businesses:

- Reduce customer churn
- Increase customer retention
- Improve revenue forecasting
- Identify high-risk customers
- Improve marketing strategies


