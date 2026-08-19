# Bank Fraud Detection

A machine learning pipeline for detecting fraudulent bank transactions in a highly imbalanced transaction dataset. The project focuses on feature engineering, imbalance-aware learning, model comparison, and decision-threshold optimization to maximize fraud detection while explicitly evaluating false-positive tradeoffs.

## Overview

The dataset contains **6.36M+ transactions**, with only **8,213 fraudulent transactions (~0.13%)**.

This extreme class imbalance makes accuracy a poor primary metric. The project therefore emphasizes **PR-AUC, ROC-AUC, precision, recall, and confusion-matrix analysis**.

### Objectives

- Analyze and preprocess large-scale transaction data
- Engineer transaction and balance-based features
- Handle severe class imbalance
- Compare Logistic Regression, Random Forest, and XGBoost
- Optimize the fraud decision threshold
- Save the final model and inference configuration

---

## ML Pipeline

```text
Transaction Data
       │
       ▼
Data Cleaning & EDA
       │
       ▼
Feature Engineering
       │
       ├── Log transaction amount
       ├── High-value transaction flag
       └── Balance-difference features
       │
       ▼
Stratified Train/Test Split
       │
       ▼
Imbalance-Aware Training
       │
       ├── Logistic Regression
       ├── Random Forest
       └── XGBoost
       │
       ▼
Model Evaluation
       │
       ├── ROC-AUC
       └── PR-AUC
       │
       ▼
Threshold Optimization
       │
       ▼
Final XGBoost Model
       │
       ▼
Fraud Risk Score / Alert
