# E‑Commerce Shipping Delay Analysis

## Overview
Academic machine learning project using an e‑commerce shipping dataset from Kaggle to predict whether customer orders arrive on time. The goal is to understand which factors drive delays and compare different classification algorithms. [file:73]

## Dataset
- Source: Customer analytics dataset from Kaggle (10,999 rows, 12 variables). [file:73]
- Features: warehouse block, mode of shipment, customer care calls, customer rating, cost of product, prior purchases, product importance, gender, discount offered, weight in grams.
- Target: `Reached.on.time` (0 = late, 1 = on‑time). [file:73]

## Data Pre‑processing
- Removed irrelevant ID column.
- Checked for missing values and inspected distributions.
- Encoded categorical features:
  - One‑hot encoding for warehouse block.
  - Ordinal encoding for product importance and mode of shipment.
- Detected and removed outliers using Z‑Score and compared model performance before and after.
- Applied Min‑Max scaling to numerical features. [file:73]

## Experiment Design
We compared three versions of the dataset: [file:73]
1. **Base model** – fully pre‑processed data.
2. **Feature‑selection model** – kept only top algorithmic features (e.g. weight in gms, discount offered).
3. **Hypothesized model** – dropped low‑impact features based on EDA and domain reasoning (e.g. gender, warehouse block).

Algorithms and tools:
- Logistic Regression, Decision Tree, Random Forest, SGD, SVM.
- Hyperparameter tuning with `GridSearchCV` and repeated stratified k‑fold cross‑validation. [file:73]

## Key Results
- Logistic Regression achieved around 63% accuracy and was the weakest model across variants. [file:73]
- Decision Trees initially overfit (100% train vs ~64% test accuracy), but limiting depth to 5 improved generalization (≈67% test accuracy, ROC ≈0.72). [file:73]
- Random Forest and SVM performed best, with test accuracies around 66–67%, F1 ≈0.63–0.68, and ROC AUC up to ~0.75 on the hypothesized feature set. [file:73]
- Across models, **weight in grams, cost of product, and discount offered** consistently ranked as the most important predictors of on‑time delivery. [file:73]

## Takeaways & Future Work
- Feature engineering and cost‑sensitive metrics (especially focusing on late deliveries) could be more informative than raw accuracy.
- Future improvements include testing gradient boosting methods, calibrating probabilities, and optimizing business‑oriented metrics such as cost of late shipments. [web:64][web:67]

## Team
Group project for an Applied AI / Data Analytics course. My contributions included feature engineering decisions, model comparison, and interpretation of feature importance and confusion matrices. [file:73]
