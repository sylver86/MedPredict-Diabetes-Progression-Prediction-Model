# MedPredict — Diabetes Progression Prediction

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Regression](https://img.shields.io/badge/Model-Linear%20Regression-blue)

## Overview

Regression model to predict diabetes disease progression one year after a clinical baseline, using the scikit-learn Diabetes dataset (442 patients, 10 features). Lasso regularization drives feature selection down to 3 key predictors; the final model is validated against Ridge, full-Lasso, and Random Forest baselines.

Clinical goal: provide an interpretable, data-driven tool to support personalized treatment planning.

---

## Results

| Model | Features | R² | MSE |
|-------|----------|----|-----|
| **Linear Regression (selected)** | **3 (bmi, s5, bp)** | **0.45** | **2891** |
| Ridge Regression | 10 (all) | 0.43 | 2983 |
| Lasso Regression | 10 (all) | 0.41 | 3104 |
| Random Forest | 10 (all) | 0.39 | 3201 |

R²=0.45 with only 3 features on a 442-record clinical dataset is a strong baseline — the selected model trades marginal accuracy for full interpretability, which is preferable in a clinical decision-support context.

**Key predictors identified by Lasso:**

| Feature | Description | Effect |
|---------|-------------|--------|
| `bmi` | Body Mass Index | Strongest positive predictor |
| `s5` | Log serum triglycerides | Strong positive correlation |
| `bp` | Average blood pressure | Moderate positive correlation |

---

## Workflow

1. **EDA** — distributions, correlation matrix, scatter plots (Matplotlib/Seaborn)
2. **Feature selection** — Lasso shrinks 7 of 10 coefficients to zero
3. **Model training** — Linear Regression on 3 selected features
4. **Evaluation** — MSE and R² on held-out test set
5. **Comparison** — Ridge, Lasso, RandomForest on full feature set
6. **Export** — Final model serialized to `diabetes_model.pkl` via pickle

---

## Dataset

| Attribute | Detail |
|-----------|--------|
| Source | `sklearn.datasets.load_diabetes()` |
| Records | 442 patients |
| Features | 10 (age, sex, bmi, bp, s1–s6) — all mean-centred and scaled |
| Target | Quantitative disease progression at 1 year |

---

## Setup

```bash
git clone https://github.com/sylver86/10-medpredict-diabetes-ml.git
cd 10-medpredict-diabetes-ml

pip install scikit-learn pandas matplotlib seaborn

# Run the full analysis
jupyter notebook "Progetto MedPredict_ Previsione della Progressione del Diabete.ipynb"
```

The trained model is saved as `diabetes_model.pkl` for deployment.

---

## Technologies

`Python 3.8+` · `scikit-learn` · `pandas` · `Matplotlib` · `Seaborn` · `pickle`
