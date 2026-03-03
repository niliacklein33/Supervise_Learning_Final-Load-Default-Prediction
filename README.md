# Loan Default Prediction

This project builds and compares machine learning models to predict whether a borrower will default on a loan using the **Give Me Some Credit** dataset from Kaggle.

## Project Overview

Loan default prediction is an important problem in financial risk management. Lenders aim to identify high-risk borrowers early in order to reduce potential losses and improve lending decisions.

In this project, multiple supervised learning models were trained and evaluated to predict whether a borrower would experience **serious delinquency within two years**.

Because loan defaults are relatively rare (~6.7% of the dataset), model performance was evaluated using **Precision–Recall metrics** in addition to ROC-AUC.

## Models Evaluated

The following models were implemented and compared:

- Logistic Regression (baseline)
- Random Forest
- Gradient Boosting (HistGradientBoostingClassifier)

Performance was compared using ROC-AUC and Precision–Recall curves. Gradient Boosting demonstrated the best overall performance and was selected for hyperparameter tuning.

## Final Model Performance

After tuning and threshold optimization, the final Gradient Boosting model achieved:

- **ROC-AUC:** 0.868  
- **PR-AUC:** 0.408  
- **Recall (Default Class):** 56%  
- **F1-score:** 0.446  

The final model improves the ability to identify high-risk borrowers while maintaining a reasonable false positive rate.

## Repository Contents

- `notebook.ipynb` – Full analysis including EDA, model development, evaluation, and tuning
- `slides/` – Presentation slides summarizing the project
- https://drive.google.com/file/d/1SX-WHslowHPgiRiMHWjaR01xoF8_qsSX/view?usp=drive_link – Recorded presentation of the project

## Dataset

The dataset used is the **Give Me Some Credit** dataset from Kaggle:

https://www.kaggle.com/competitions/GiveMeSomeCredit

It contains borrower financial information such as credit utilization, debt ratios, income, and delinquency history.

## Key Techniques Used

- Exploratory Data Analysis (EDA)
- Handling imbalanced classification problems
- Logistic Regression
- Random Forest
- Gradient Boosting
- Hyperparameter tuning with cross-validation
- Threshold optimization for imbalanced datasets

## Conclusion

Gradient Boosting provided the strongest performance for this credit risk prediction task. The final model improves detection of potential defaulters compared to baseline approaches and demonstrates the value of tree-based ensemble methods for imbalanced financial prediction problems.
