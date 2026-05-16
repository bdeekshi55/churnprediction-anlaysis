# RetainX AI

## AI-Powered Customer Churn Prediction & Business Intelligence Platform

This is your complete real-time Data Analyst project structure for GitHub, resume, LinkedIn, Power BI, SQL, Python, and Streamlit.
 1. Project Title

```text id="0n9j0z"
RetainX AI — AI-Powered Customer Churn Prediction & Business Intelligence Platform
```

---

# 2. Project Problem Statement

```text id="jmd8h2"
Customer churn is a major challenge for telecom and subscription-based businesses. Companies lose revenue when customers discontinue services. This project helps identify churn patterns, analyze customer behavior, predict churn risk using Machine Learning, and generate business insights through dashboards and analytics.
```

---

# 3. Business Goal

```text id="vfdjlwm"
The goal of this project is to help businesses:
- Reduce customer churn
- Improve retention
- Identify high-risk customers
- Increase customer lifetime value
- Support data-driven decisions
```

---

# 4. Tech Stack

| Technology   | Usage              |
| ------------ | ------------------ |
| Python       | Data analysis      |
| SQL          | Data querying      |
| Power BI     | Dashboard          |
| Pandas       | Data cleaning      |
| NumPy        | Data operations    |
| Scikit-learn | Machine Learning   |
| Streamlit    | Web application    |
| Plotly       | Interactive charts |
| OpenAI API   | AI insights        |

---

# 5. Dataset

Use this dataset:

[Telco Customer Churn Dataset](https://www.kaggle.com/datasets/blastchar/telco-customer-churn?utm_source=chatgpt.com)

Download:

```text id="e6jlwm"
WA_Fn-UseC_-Telco-Customer-Churn.csv
```

---

# 6. Final Project Folder Structure

```text id="v0n98t"
RetainX_AI/
│
├── data/
│   └── customer_churn.csv
│
├── notebooks/
│   └── churn_analysis.ipynb
│
├── sql_queries/
│   └── queries.sql
│
├── dashboards/
│   └── retainx_dashboard.pbix
│
├── streamlit_app/
│   └── app.py
│
├── models/
│   └── churn_model.pkl
│
├── screenshots/
│
├── reports/
│
├── requirements.txt
│
└── README.md
```

---

# 7. requirements.txt

```python id="x3mjlwm"
pandas
numpy
matplotlib
plotly
streamlit
scikit-learn
openai
jupyter
```

---

# 8. Data Cleaning Python Code

## analysis.py

```python id="6g9nlv"
import pandas as pd

# Load dataset
df = pd.read_csv("data/customer_churn.csv")

# Check missing values
print(df.isnull().sum())

# Remove duplicates
df.drop_duplicates(inplace=True)

# Convert TotalCharges column
df['TotalCharges'] = pd.to_numeric(
    df['TotalCharges'],
    errors='coerce'
)

# Remove null rows
df.dropna(inplace=True)

# Dataset information
print(df.info())

print(df.head())
```

---

# 9. Exploratory Data Analysis

## Churn Distribution

```python id="bjlwm4"
print(df['Churn'].value_counts())
```

---

## Monthly Revenue

```python id="h42ax8"
monthly_revenue = df['MonthlyCharges'].sum()

print(monthly_revenue)
```

---

## Contract Analysis

```python id="ndrw1v"
contract_analysis = df.groupby(
    'Contract'
)['customerID'].count()

print(contract_analysis)
```

---

# 10. SQL Queries

## Total Customers

```sql id="xlnjlwm"
SELECT COUNT(*) AS Total_Customers
FROM customers;
```

---

## Churn Rate

```sql id="1gyl9w"
SELECT 
    Churn,
    COUNT(*) AS Customers
FROM customers
GROUP BY Churn;
```

---

## Revenue by Contract Type

```sql id="q4rjlwm"
SELECT 
    Contract,
    SUM(MonthlyCharges) AS Revenue
FROM customers
GROUP BY Contract;
```

---

## High Revenue Customers

```sql id="m9wj1k"
SELECT 
    customerID,
    MonthlyCharges
FROM customers
ORDER BY MonthlyCharges DESC
LIMIT 10;
```

---

# 11. Machine Learning Model

## Churn Prediction

```python id="w4qjlwm"
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

# Features
X = df[['MonthlyCharges']]

# Target
y = df['Churn']

# Split dataset
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2
)

# Model
model = RandomForestClassifier()

# Train
model.fit(X_train, y_train)

# Predictions
predictions = model.predict(X_test)

# Accuracy
print(
    accuracy_score(y_test, predictions)
)
```

---

# 12. Streamlit App

## app.py

```python id="r7jlwm"
import streamlit as st
import pandas as pd

# Load dataset
df = pd.read_csv(
    "data/customer_churn.csv"
)

# App title
st.title("RetainX AI")

st.subheader(
    "Customer Churn Analytics Dashboard"
)

# Dataset preview
st.write(df.head())

# Filter
contract = st.selectbox(
    "Select Contract Type",
    df['Contract'].unique()
)

filtered = df[
    df['Contract'] == contract
]

st.write(filtered)
```

Run application:

```bash id="49jlwm"
streamlit run app.py
```

---

# 13. Power BI Dashboard Pages

# Dashboard 1 — Executive Overview

KPIs:

* Total Customers
* Revenue
* Churn Rate
* Retention Rate

Charts:

* Monthly revenue trend
* Churn analysis
* Revenue breakdown

---

# Dashboard 2 — Customer Insights

Charts:

* Customer demographics
* Contract analysis
* Payment method analysis
* Internet service analysis

---

# Dashboard 3 — Churn Prediction

Charts:

* High-risk customers
* Predicted churn probability
* Retention opportunities

---

# Dashboard 4 — Revenue Intelligence

Charts:

* Revenue trends
* Revenue loss analysis
* Customer segment revenue

---

# 14. KPIs to Show

| KPI                      | Meaning                   |
| ------------------------ | ------------------------- |
| Churn Rate               | Lost customers percentage |
| Retention Rate           | Retained customers        |
| Monthly Revenue          | Total business revenue    |
| Average Revenue Per User | Revenue per customer      |
| Customer Lifetime Value  | Long-term customer value  |

---

# 15. AI Business Insights

Example AI-generated insights:

```text id="g8jlwm"
- Month-to-month customers show higher churn risk.
- Electronic check users churn more frequently.
- Long-term contracts improve customer retention.
- Fiber optic customers generate higher revenue.
```

---

# 16. Resume Project Description

```text id="jlwm59"
RetainX AI — AI-Powered Customer Churn Prediction & Business Intelligence Platform

Developed an end-to-end customer churn analytics platform using Python, SQL, Power BI, and Machine Learning to analyze customer behavior, predict churn risk, and improve retention strategies. Built interactive dashboards, predictive models, KPI tracking systems, and AI-generated business insights to support data-driven business decisions.



her-level project for 2026 Data Analyst and BI Analyst roles.
