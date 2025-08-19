# Customer Churn Analysis Project

## Overview

This project focuses on predicting customer churn for an e-commerce marketplace (Olist) using survival analysis techniques. The goal is to transition from reactive to proactive customer retention by identifying high-risk customers and understanding the key drivers of churn.

## Objectives

1. **Survival Analysis**: Estimate the probability of a customer remaining active after specific time periods (e.g., 6 months, 1 year, 2 years).
2. **Churn Drivers**: Identify customer characteristics (e.g., geographic location, payment type, purchase behavior) that are strong predictors of churn.

## Dataset

The analysis is based on the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), which contains information on 100,000 orders from 2016 to 2018. Key datasets used include:
- `olist_customers_dataset.csv`
- `olist_orders_dataset.csv`
- `olist_order_payments_dataset.csv`

## Methodology

### Data Preprocessing
- Merged customer, order, and payment datasets.
- Filtered for delivered orders and aggregated payment information.
- Engineered features such as recency, frequency, and monetary value (RFM metrics).

### Survival Analysis
- **Kaplan-Meier Estimator**: Used to estimate survival probabilities and visualize survival curves.
- **Cox Proportional Hazards Model**: Identified significant predictors of churn and quantified their impact on survival times.

### Key Features
- **Churn Definition**: Customers with recency exceeding 180 days are considered churned.
- **RFM Metrics**: Quantile-based bins for first payment value and average monetary value.
- **Group Comparisons**: Survival curves and statistical tests for customer state, payment type, and payment value bins.

## Results

1. **Survival Probabilities**:
   - Median tenure: 152 days.
   - Survival probability after 6 months: 46.24%.
   - Survival probability after 1 year: 34.24%.

   ![Kaplan-Meier Survival Curve](images/km_survival_curve.png)

2. **High-Risk Customers**:
   - Identified top 10 customers with the lowest survival times.

3. **Significant Predictors**:
   - Payment type significantly impact churn risk.

## Visualizations

1. **RFM Metrics Distribution**:
   ![RFM Metrics Distribution](images/rfm_metrics_distribution.png)

2. **Kaplan-Meier Survival Curves by Customer Groups**:
   ![Survival Curves by Customer State](images/survival_curves_customer_state.png)

   ![Survival Curves by Payment Type](images/survival_curves_payment_type.png)

3. **Partial Effects of Covariates on Survival Outcomes**:
   ![Partial Effects](images/partial_effects_covariates.png)

## Conclusion

This project provides actionable insights into customer churn, enabling the e-commerce marketplace to implement targeted retention strategies. Future work could include incorporating additional features and exploring advanced machine learning models for churn prediction.