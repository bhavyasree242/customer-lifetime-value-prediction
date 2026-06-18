# Customer Lifetime Value Prediction using RFM Analysis and Random Forest

## Project Overview

This project predicts Customer Lifetime Value (CLV) using customer transaction data. The objective is to identify high-value customers, segment customers based on their purchasing behavior, and generate business insights that support customer retention and marketing strategies.

The project combines RFM (Recency, Frequency, Monetary) Analysis with a Random Forest Regression model to estimate future customer value.

---

## Objectives

- Clean and preprocess customer transaction data
- Perform RFM Analysis
- Engineer customer-level features
- Build a Random Forest Regression model
- Predict Customer Lifetime Value (CLV)
- Segment customers into Low, Medium, and High CLV groups
- Generate business insights through visualizations

---

## Project Workflow

### 1. Data Preprocessing

- Removed missing values
- Removed duplicate records
- Removed returned/cancelled transactions
- Created Sales feature

### 2. Feature Engineering

RFM Metrics:

- Recency: Days since last purchase
- Frequency: Number of purchases
- Monetary: Total spending

Additional Feature:

- Average Order Value (AOV)

### 3. Customer Segmentation

Customers were segmented into:

- Low CLV
- Medium CLV
- High CLV

### 4. Machine Learning Model

Algorithm Used:

- Random Forest Regressor

Train-Test Split:

- 80% Training Data
- 20% Testing Data

### 5. Model Evaluation

Performance Metrics:

- MAE: 144.77
- RMSE: 734.01

---

## Key Insights

- High CLV customers contribute significantly more revenue than other segments.
- Customers with higher purchase frequency generally have higher CLV.
- Customer spending is highly skewed, with a small group generating a large portion of revenue.
- RFM metrics are effective indicators of customer value.
- Random Forest Regression successfully predicted customer value with reasonable accuracy.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
  
---

## Author

A Bhavya Sree
