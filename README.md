# Natpay: UPI Fraud Detection & Analytics Platform

## Project Overview

Natpay is a machine learning-based fraud detection and analytics platform designed to identify suspicious UPI transactions and provide useful insights through interactive Power BI dashboards.

The project focuses on detecting fraudulent payment activities, understanding customer transaction patterns, and helping businesses make better decisions through data-driven analysis.

## Problem Statement

With the increasing use of UPI payments, identifying fraudulent transactions has become an important challenge for financial institutions.

The main objectives of this project are:
- Detect suspicious transactions in highly imbalanced datasets.
- Reduce false fraud alerts and avoid unnecessary customer inconvenience.
- Provide clear fraud insights through interactive dashboards.
- Support better monitoring and investigation of suspicious activities.

## Solution & Implementation

### 1. Data Preparation
- Created a synthetic dataset containing 10,000 UPI transactions.
- Maintained a 2% fraud and 98% legitimate transaction distribution.
- Included transaction amount, time, merchant category, location, and customer activity.

### 2. Feature Engineering
- Extracted transaction hour, day, and time-based patterns.
- Analyzed customer spending habits and transaction frequency.
- Identified unusual spending behavior and potentially risky transactions.
- Created additional indicators to improve fraud identification.

### 3. Machine Learning
Implemented and evaluated multiple classification models:
- Random Forest
- XGBoost
- Ensemble Learning

Model performance was measured using:
- Precision and Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

**Note:** The models achieved 100% accuracy on the synthetic dataset because the generated fraud patterns were intentionally designed to be easily distinguishable. This result should not be considered evidence of real-world fraud detection performance.

### 4. Power BI Analytics
Developed 5 interactive dashboards with 40+ DAX measures to analyze:
- Fraud detection trends
- Transaction patterns and suspicious activities
- Geographic fraud distribution
- Financial loss and prevention metrics
- Overall fraud monitoring KPIs

## Business Impact

### Financial Analysis
- Estimated fraud prevention value: ₹2.85 million.
- Calculated approximately 1300% ROI based on an assumed system cost of ₹2 lakh.
- No false positives observed on the evaluated synthetic dataset.

### Operational Benefits
- Simplified fraud monitoring through interactive dashboards.
- Improved visibility into suspicious transaction patterns.
- Enabled faster analysis using dashboard filters and drill-through features.
- Reduced the need for manual transaction analysis in the simulated workflow.

## Technology Stack

**Programming & Machine Learning**
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost

**Business Intelligence & Visualization**
- Power BI
- DAX
- Data Modeling
- Looker Studio

**Development Tools**
- Google Colab
- GitHub