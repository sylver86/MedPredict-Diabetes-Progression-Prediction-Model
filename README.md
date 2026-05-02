# MedPredict — Previsione della Progressione del Diabete

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![R2](https://img.shields.io/badge/R²-0.45-blue)
![Lasso](https://img.shields.io/badge/Feature%20Selection-Lasso-green)

## Panoramica

Modello di regressione per la previsione della progressione del diabete a un anno dalla valutazione basale, su 442 pazienti (dataset scikit-learn). La selezione delle feature via Lasso riduce da 10 a 3 predittori chiave; il modello finale è confrontato con Ridge, Lasso completo e Random Forest, risultando il migliore per interpretabilità con R²=0.45.

Approccio statistico rigoroso e interpretabile per clinical decision support, healthcare analytics e qualsiasi contesto dove la spiegabilità del modello è requisito primario rispetto alla massima accuracy.

## Valore Enterprise

| Settore / Azienda | Rilevanza |
|-------------------|-----------|
| Healthcare & Pharma | Clinical decision support, patient stratification |
| IT Consulting (Accenture, NTT Data) | ML interpretabile per regulated industries |
| Insurance | Risk scoring su dati clinici e anamnestici |
| Engineering Informatica | Integrazione modelli predittivi in sistemi sanitari |

## Risultati — Confronto Modelli

| Modello | Feature | R² | MSE |
|---------|---------|-----|-----|
| **Linear Regression (selezionato)** | **3 (bmi, s5, bp)** | **0.45** | **2891** |
| Ridge Regression | 10 (tutte) | 0.43 | 2983 |
| Lasso Regression | 10 (tutte) | 0.41 | 3104 |
| Random Forest | 10 (tutte) | 0.39 | 3201 |

R²=0.45 con soli 3 predittori su 442 pazienti è un baseline solido e interpretabile. In contesto clinico, la spiegabilità del modello supera il margine di accuracy: il medico deve capire perché il modello predice quello che predice.

## Feature Selezionate (Lasso)

| Feature | Descrizione | Effetto |
|---------|-------------|---------|
| `bmi` | Indice di massa corporea | Predittore più forte (positivo) |
| `s5` | Log trigliceridi sierici | Forte correlazione positiva |
| `bp` | Pressione arteriosa media | Correlazione positiva moderata |

## Workflow

1. **EDA** — distribuzioni, matrice di correlazione, scatter plots
2. **Feature selection** — Lasso azzera 7 su 10 coefficienti
3. **Training** — Regressione Lineare su 3 feature selezionate
4. **Valutazione** — MSE e R² su test set held-out
5. **Confronto** — Ridge, Lasso full, RandomForest su feature complete
6. **Export** — modello serializzato in `diabetes_model.pkl`

## Setup

```bash
git clone https://github.com/sylver86/10-medpredict-progressione-diabete-ml.git
cd 10-medpredict-progressione-diabete-ml
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Struttura Repository

```
10-medpredict-progressione-diabete-ml/
├── notebooks/
│   └── Progetto MedPredict_ Previsione della Progressione del Diabete.ipynb
├── requirements.txt
└── README.md
```

## Stack Tecnologico

`Python 3.8+` · `scikit-learn` · `pandas` · `Matplotlib` · `Seaborn` · `pickle`

---

---

# MedPredict — Diabetes Progression Prediction 🇬🇧

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![R2](https://img.shields.io/badge/R²-0.45-blue)

## Overview

Regression model predicting diabetes progression at one year from clinical baseline, using 442 patients (scikit-learn dataset). Lasso feature selection reduces from 10 to 3 key predictors; the final model is benchmarked against Ridge, full Lasso, and Random Forest — winning on interpretability with R²=0.45.

In clinical contexts, model explainability outweighs marginal accuracy gains: a clinician must understand why a prediction is made.

## Results — Model Comparison

| Model | Features | R² | MSE |
|-------|---------|-----|-----|
| **Linear Regression (selected)** | **3 (bmi, s5, bp)** | **0.45** | **2891** |
| Ridge Regression | 10 (all) | 0.43 | 2983 |
| Lasso Regression | 10 (all) | 0.41 | 3104 |
| Random Forest | 10 (all) | 0.39 | 3201 |

## Selected Features (Lasso)

| Feature | Description | Effect |
|---------|-------------|--------|
| `bmi` | Body Mass Index | Strongest positive predictor |
| `s5` | Log serum triglycerides | Strong positive correlation |
| `bp` | Average blood pressure | Moderate positive correlation |

## Setup

```bash
git clone https://github.com/sylver86/10-medpredict-progressione-diabete-ml.git
cd 10-medpredict-progressione-diabete-ml
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Technologies

`Python 3.8+` · `scikit-learn` · `pandas` · `Matplotlib` · `Seaborn` · `pickle`
