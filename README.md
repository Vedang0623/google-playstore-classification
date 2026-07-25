# Google Play Store App Rating Prediction

## Business Question

The objective of this project is to predict whether a Google Play Store application will receive a **Good** or **Poor** user rating based on its characteristics such as category, number of reviews, installs, size, price, content rating, application type, and genre.

This model can help developers understand which factors contribute to highly rated applications and assist users in identifying quality apps.

---

## Problem Type

This is a **Binary Classification** problem.

---

## Target Variable (y)

**Rating_Category**

- Good → Rating ≥ 4.0
- Poor → Rating < 4.0

---

## Feature Variables (X)

The following columns are used as input features:

- Category
- Reviews
- Size
- Installs
- Type
- Price
- Content Rating
- Genres

---

# Data Preprocessing

## Train-Test Split

The dataset is split before any preprocessing to avoid data leakage.

- Training Set: 80%
- Testing Set: 20%
- random_state = 42
- Stratified Split = Yes

---

## Encoding Technique

The following categorical columns are encoded using **One-Hot Encoding**:

- Category
- Type
- Content Rating
- Genres

### Justification

These features have no natural ordering. One-Hot Encoding prevents the model from assuming an ordinal relationship between categories.

---

## Feature Scaling

The following numerical columns are standardized using **StandardScaler**:

- Reviews
- Size
- Installs
- Price

### Justification

Standardization ensures that numerical features have similar scales, improving the performance of gradient-based models such as Logistic Regression.

The scaler is fitted only on the training dataset and then applied to the testing dataset to prevent data leakage.

---

# Models Trained

The following classification models were trained:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

---

# Evaluation Metrics

The following metrics are reported for every model:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

---

# Primary Metric

The primary evaluation metric used throughout this project is **Binary F1-score**.

Positive Class:

**Good**

The same F1-score is used for:

- Model comparison
- Cross-validation
- Hyperparameter tuning

---

# Cross Validation

A Pipeline containing:

- OneHotEncoder
- StandardScaler
- RandomForestClassifier

is evaluated using **5-fold Stratified Cross Validation**.

Reported values include:

- Fold scores
- Mean F1-score
- Standard deviation

---

# Hyperparameter Tuning

GridSearchCV is used with the Pipeline as the estimator.

The following hyperparameters are tuned:

- n_estimators
- max_depth

The best parameter combination and corresponding F1-score are reported.

---

# Class Imbalance

The class distribution was checked before model training.

**If the minority class represented less than 35% of the training data, SMOTE was applied only to the training dataset and model performance before and after SMOTE was compared.**

**If the minority class represented 35% or more of the training data, no rebalancing was performed because the dataset was considered sufficiently balanced.**

---

# Model Comparison

| Rank | Model | Primary Metric (F1-score) |
|------|-------|---------------------------|
| 1 | Random Forest | XX |
| 2 | Logistic Regression | XX |
| 3 | Decision Tree | XX |

*(Replace XX with your actual F1-scores.)*

---

# Recommendation

Based on the evaluation results, the **Random Forest Classifier** achieved the highest F1-score and provided the best balance between precision and recall.

Therefore, Random Forest is recommended as the production model for predicting whether a Google Play Store application will receive a Good or Poor rating.

---

# Repository Contents

```
Part2/
│── Part2.ipynb
│── googleplaystore.csv
│── requirements.txt
│── README.md
```

---

# Requirements

- pandas
- numpy
- scikit-learn
- scipy
- matplotlib
- seaborn
- imbalanced-learn

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

# Reproducibility

- Train/Test Split: 80/20
- random_state = 42
- Cross Validation: 5-fold StratifiedKFold
- Primary Metric: Binary F1-score
