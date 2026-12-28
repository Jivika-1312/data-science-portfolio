# Telco Customer Churn Prediction

**Machine Learning · Classification**

## Project Overview

This project focuses on analyzing customer data and predicting whether customers are likely to leave a telecommunications service.

## Objectives
- Explore customer information and churn patterns.
- Clean and preprocess the dataset.
- Perform exploratory data analysis.
- Build a machine learning classification model.
- Evaluate model performance.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn.

## Model Evaluation & Results

- **Accuracy:** 79.28%
- **Precision:** 0.74 (Macro Avg)
- **Recall:** 0.70 (Macro Avg)
- **F1-Score:** 0.71 (Macro Avg)

### Confusion Matrix

```text
[[927 108]
 [184 190]]
```

The model achieved 79.28% accuracy. However, its recall for customers who churned (Class 1) is 0.51, indicating scope for improvement in identifying churn cases.

## Files
- `Telco_Churn.ipynb` – Complete data analysis and prediction workflow.

## Dataset Source
[WA_Fn-UseC_-Telco-Customer-Churn.csv]

