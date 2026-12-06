# Machine Learning Lab Project

An end-to-end machine learning project covering the three core task types on real datasets: regression, classification, and clustering.



## Overview

| Task | Dataset | Goal |
|------|---------|------|
| Regression | Housing | Predict house prices |
| Classification | Diabetes | Predict diabetic outcome (yes/no) |
| Clustering | Credit Card (CC General) | Group customers into similar segments |

## What's Inside

**1. Preprocessing & EDA**
- Encoding yes/no columns, dropping extra columns, handling invalid zeros and missing values (mean imputation)
- Histograms, count plots, box plots, scatter plots, and correlation heatmaps

**2. Regression**
- Linear Regression three ways: gradient descent (from scratch), closed-form (normal equation), and scikit-learn
- Lasso, Ridge, and SVR (RBF kernel)
- Metrics: R², MSE, RMSE, MAE

**3. Classification**
- Logistic Regression from scratch (sigmoid + gradient descent)
- Scikit-learn: Logistic Regression, SVC, Naive Bayes, Decision Tree (with tree visualization)

**4. Deep Learning**
- ANN / MLP for both regression and classification

**5. Clustering**
- Unsupervised customer segmentation on credit card data

## Project Structure

```
├── ML_LAB_PROJ.ipynb           # Main notebook
├── Housing_regression.xlsx
├── diabetes_classification.xlsx
├── CC GENERAL_unsup.xlsx
├── code.pdf                    # PDF export of the code
└── ML_CONCEPTS.txt             # Notes on the concepts used
```

## Getting Started

```bash
git clone https://github.com/<your-username>/machine-learning-lab-project.git
cd machine-learning-lab-project
pip install numpy pandas matplotlib seaborn scikit-learn openpyxl jupyter
jupyter notebook ML_LAB_PROJ.ipynb
```

## Key Concepts Demonstrated
- Train/test split (80/20) and feature scaling without data leakage
- Gradient descent vs. closed-form solutions
- Regularization (Lasso vs. Ridge)
- Model comparison using standard evaluation metrics
