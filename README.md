# End-to-End Churn Prediction (Baseline ML Model)

## Overview
This project implements a complete end-to-end Machine Learning pipeline to predict customer churn for a subscription-based company. The goal is to build a **baseline churn prediction model**, focusing on correctness, clarity, and understanding rather than performance optimization.

The dataset used is the **Telco Customer Churn Dataset**, where churn is a binary outcome indicating whether a customer leaves the service.

---

## Problem Statement
Customer churn prediction is a binary classification problem:
- `1` → Customer churned
- `0` → Customer retained

The objective is to train a baseline Machine Learning model that can predict churn using historical customer data and analyze its performance and limitations.

---

## Tools & Libraries Used
- Python
- pandas
- numpy
- scikit-learn
- matplotlib / seaborn (for visualization)

---

## Project Workflow
The project follows a structured ML pipeline:

1. **Dataset Loading & Inspection**
   - Loaded the CSV dataset
   - Checked shape, data types, missing values, and duplicates

2. **Feature & Target Identification**
   - Target variable: `Churn`
   - Features: All remaining columns
   - Converted churn labels to binary format

3. **Data Preprocessing**
   - Identified categorical and numerical features
   - Converted `TotalCharges` to numeric
   - Handled missing values using median
   - Applied one-hot encoding to categorical variables

4. **Train / Validation / Test Split**
   - Split data into 70% train, 15% validation, and 15% test
   - Used stratification to preserve class distribution
   - Fixed random state for reproducibility

5. **Baseline Model Training**
   - Used Logistic Regression with default parameters
   - Trained only on the training dataset

6. **Model Evaluation**
   - Evaluated accuracy on validation and test sets (≈ 80%)
   - Used confusion matrix to analyze prediction errors
   - Explained False Positives and False Negatives in business context

7. **Error Analysis & Limitations**
   - Identified where the model makes mistakes
   - Discussed why False Negatives are more costly
   - Explained why accuracy alone is misleading
   - Listed limitations of the baseline model

---

## Key Results
- Validation Accuracy: ~80%
- Test Accuracy: ~80%
- The model generalizes well but misses a notable number of churned customers.
- False Negatives are the most critical error type in churn prediction.

---

## Limitations & Future Improvements
- The model does not explicitly handle class imbalance
- Only linear relationships are captured
- Feature interactions are not modeled
- No hyperparameter tuning was performed
- Techniques like SMOTE, class weighting, or advanced models can be explored in future work

---

## Conclusion
This project demonstrates a complete and correct baseline Machine Learning pipeline for churn prediction. While the model provides reasonable performance, further improvements are required to better capture churn behavior and reduce costly errors.

---
