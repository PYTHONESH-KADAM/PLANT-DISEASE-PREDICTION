# Plant Disease Prediction using Machine Learning

A machine learning project that predicts plant disease presence using environmental and soil parameters, comparing multiple classification algorithms to identify the best-performing model. This work was also published as a research paper: *"Prediction of Plant Disease using Machine Learning and Statistical Modeling Techniques"* (BVUDET, Themed Section: Engineering and Technology).

## Overview
Plant disease is a major threat to agricultural productivity. This project builds a binary classification system (healthy vs. unhealthy) using environmental features to predict disease presence, enabling early detection and intervention in agricultural systems.

## Dataset
- **Source**: [Kaggle](https://www.kaggle.com/datasets)
- **Size**: 10,000 plant health records
- **Features**: Temperature (15–40°C), Humidity (20–80%), Rainfall (0–100mm), Soil pH (4–9)
- **Target**: Binary classification (0 = healthy, 1 = unhealthy)
- No missing/null values in the dataset

## Methodology
1. **Exploratory Data Analysis** — statistical summaries, distribution analysis (histograms/box plots), correlation matrix, IQR-based outlier detection
2. **Feature Engineering** — StandardScaler normalization, interaction terms between correlated features, polynomial features
3. **Data Quality Assurance** — duplicate removal, range validation, consistency checks
4. **Train-Test Split** — 70:30 split with stratified 5-fold cross-validation

## Algorithms Implemented
- Logistic Regression
- Decision Tree (CART & C4.5)
- Naive Bayes (Gaussian, Categorical, Bernoulli, Multinomial variants)
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)

## Results Summary

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.767 | 0.700 | 0.592 | 0.114 | 0.191 |
| Decision Tree | 0.778 | 0.688 | 0.704 | 0.700 | 0.704 |
| Naive Bayes | 0.765 | 0.432 | 0.102 | 0.163 | 0.677 |
| Random Forest | 0.863 | 0.779 | 0.600 | 0.677 | 0.806 |
| SVM | 0.826 | 0.740 | 0.459 | 0.560 | 0.788 |
| KNN | 0.835 | 0.705 | 0.552 | 0.606 | 0.778 |

**Best performing model: Random Forest**, with the highest accuracy (86.4%) and ROC-AUC (0.83), driven by feature importance rankings of humidity (0.35), temperature (0.28), rainfall (0.22), and soil pH (0.15).

## Tech Stack
- Python
- Scikit-learn
- Pandas, NumPy
- Matplotlib/Seaborn (visualization)

## Authors
Parth Dixit, Swayam Chindarkar, Aditya Awaghade, Aakar Sonawane — CSE-AIML, Bharati Vidyapeeth Department of Engineering & Technology, Navi Mumbai

## Key Takeaway
Ensemble methods (Random Forest) outperformed individual classifiers due to their ability to combine multiple decision trees and reduce overfitting, making them more suitable for real-world plant disease prediction tasks.
