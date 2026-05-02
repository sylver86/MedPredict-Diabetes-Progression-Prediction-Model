# 🏥 MedPredict: Clinical Decision Support & Explainable AI in Healthcare

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-ML--Lifecycle-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Lasso-Feature--Selection-green" alt="Lasso" />
  <img src="https://img.shields.io/badge/R²-0.45-blue" alt="R2" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License" />
</p>

**MedPredict** è un sistema di analisi predittiva applicato al dominio clinico, focalizzato sulla modellazione della progressione del diabete. Il progetto dimostra un approccio metodologico rigoroso basato su **Explainable AI (XAI)**, dove l'interpretabilità clinica del modello ha la priorità assoluta. Attraverso tecniche di regolarizzazione **Lasso**, il sistema identifica i biomarcatori chiave, fornendo uno strumento di supporto alle decisioni mediche (Clinical Decision Support) solido e spiegabile.

## 🏢 Valore Enterprise & Settori di Applicazione

| Settore / Ambito | Rilevanza & Benefici |
|-------------------|-----------|
| **Healthcare & Digital Health** | Supporto diagnostico e stratificazione del rischio per pazienti cronici, facilitando interventi preventivi personalizzati. |
| **Pharmaceuticals (Life Sciences)** | Identificazione di biomarcatori rilevanti durante le fasi di analisi dei dati clinici (Clinical Trials). |
| **Health Insurance** | Valutazione del rischio a lungo termine basata su parametri clinici oggettivi per la personalizzazione delle polizze sanitarie. |
| **Public Health & Policy** | Analisi epidemiologica dei fattori di rischio su scala di popolazione per il design di campagne di prevenzione. |

---

## 🎯 Executive Summary & Valore di Business
MedPredict risolve il problema della "scatola nera" nell'IA sanitaria, garantendo che ogni previsione possa essere ricondotta a parametri fisiologici chiari e misurabili.

### 🏛️ 1. Selezione Feature via Lasso (Interpretabilità)
* **Riduzione della Complessità:** Utilizzando la regolarizzazione Lasso (Least Absolute Shrinkage and Selection Operator), il modello è in grado di azzerare automaticamente i coefficienti delle variabili non significative, riducendo il set da 10 a 3 predittori critici.
* **Biomarcatori Chiave:** Il processo ha identificato nel BMI (indice di massa corporea), s5 (livelli di trigliceridi) e bp (pressione arteriosa) i driver principali della progressione della malattia, allineandosi con la letteratura medica consolidata.

### 🤖 2. Benchmark e Rigore Statistico
* **Confronto Multi-Modello:** Valutazione comparativa tra Regressione Lineare (baseline), Ridge, Lasso completo e Random Forest.
* **Ottimizzazione del Compromesso:** Nonostante i modelli non lineari (Random Forest) possano offrire performance marginalmente superiori in altri contesti, la Regressione Lineare su feature selezionate è stata scelta per la sua trasparenza e facilità di audit, requisiti fondamentali nelle *Regulated Industries*.

### ⚙️ 3. Pipeline MLOps Ready
* **Data Sanitization:** Trattamento di dati clinici pre-processati (standardizzazione) per garantire la stabilità dei coefficienti di regressione.
* **Model Serialization:** Esportazione del modello finalizzato tramite `pickle` per l'integrazione in applicazioni web mediche o dashboard per specialisti.

---

## 🏗️ Architettura del Workflow Analitico

```mermaid
graph TD
    subgraph "Data Ingestion"
        RAW[("🩺 Clinical Dataset<br/>(442 Patients)")]
    end

    subgraph "Exploratory Data Analysis"
        COR["📊 Correlation Matrices"]
        SCT["📈 Scatter Plots<br/>(Physiological Trends)"]
    end

    subgraph "Feature Selection (XAI)"
        LAS["🪄 Lasso Regularization<br/>(Sparse Model Induction)"]
        K3["✅ Selection of 3 Key Predictors<br/>(BMI, s5, BP)"]
    end

    subgraph "Model Training & Benchmarking"
        direction LR
        LRM["Linear Regression"]
        RRG["Ridge Regression"]
        RF["Random Forest"]
    end

    subgraph "Clinical Validation"
        MET["📈 Metrics: R² / MSE"]
        XAI["💡 Clinical Explainability"]
    end

    RAW --> COR --> SCT
    SCT --> LAS --> K3
    K3 --> LRM & RRG & RF
    LRM & RRG & RF --> MET
    MET --> XAI

    style RAW fill:#339af0,color:#fff
    style LAS fill:#be4bdb,color:#fff
    style XAI fill:#2ecc71,color:#fff
```

## 🛠️ Stack Tecnologico

| Layer | Tecnologia | Ruolo |
|:------|:-----------|:-----|
| 🐍 **Language** | Python 3.8+ | Core development |
| 🤖 **ML Framework** | scikit-learn | Linear models & Regularization |
| 🐼 **Data Ops** | pandas / NumPy | Medical data structuring |
| 📈 **Visualization** | Seaborn / Matplotlib | Statistical plotting |
| 📦 **Storage** | pickle | Model persistence |

## 🚀 Setup

```bash
# Clone
git clone https://github.com/sylver86/10-medpredict-progressione-diabete-ml.git
cd 10-medpredict-progressione-diabete-ml

# Install
pip install -r requirements.txt

# Run
jupyter notebook notebooks/
```

<br><br>

*Progettato e sviluppato da Eugenio Pasqua.*

---

# 🇬🇧 ENGLISH VERSION

# 🏥 MedPredict: Clinical Decision Support & Explainable AI in Healthcare

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/scikit--learn-ML--Lifecycle-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/R²-0.45-blue" alt="R2" />
</p>

**MedPredict** is a predictive analytics system applied to the clinical domain, focused on modeling diabetes progression. The project demonstrates a rigorous methodological approach based on **Explainable AI (XAI)**, where model clinical interpretability is the top priority. Through **Lasso** regularization techniques, the system identifies key biomarkers, providing a solid and explainable Clinical Decision Support tool.

## 🏢 Enterprise Value & Application Sectors

| Sector / Domain | Relevance & Benefits |
|-------------------|-----------|
| **Healthcare** | Diagnostic support and risk stratification for chronic patients, enabling personalized preventive interventions. |
| **Pharmaceuticals** | Identification of relevant biomarkers during clinical trial data analysis. |
| **Regulated Industries** | Meeting transparency requirements for AI models in critical decision-making sectors. |

---

## 🏗️ Analytical Workflow Architecture

```mermaid
graph TD
    RAW[("🩺 Clinical Data")] --> EDA["🔍 Exploratory Analysis"]
    EDA --> LAS["🪄 Lasso Selection<br/>(XAI Approach)"]
    LAS --> ML["🧠 Model Benchmarking"]
    ML --> XAI["💡 Clinical Insights<br/>(Explainable Output)"]
```

## 🧰 Technology Stack

`Python 3.8+` · `scikit-learn` · `pandas` · `Matplotlib` · `Seaborn`

<br><br>

*Designed and developed by Eugenio Pasqua.*
