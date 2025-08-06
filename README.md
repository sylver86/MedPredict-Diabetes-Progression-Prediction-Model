

# MedPredict: Diabetes Progression Prediction Model

## 1. Project Overview

This project aims to develop a regression model to predict the progression of diabetes one year after a baseline assessment. The primary goal is to provide healthcare professionals with a data-driven tool to make more informed decisions and personalize patient treatment plans.

By identifying the key factors that influence disease progression, this model can lead to:
* **Improved Patient Care:** Creating proactive and customized therapeutic plans.
* **Cost Reduction:** Preventing costly complications through early intervention.
* **Enhanced Decision Support:** Enabling faster, evidence-based clinical decisions.

## 2. Dataset

The model is built using the **Diabetes dataset**, available in the `scikit-learn` library. This dataset consists of 442 patient records with the following attributes:

* **Predictive Features (10):**
    * `age`: Age in years
    * `sex`: Patient's sex
    * `bmi`: Body Mass Index
    * `bp`: Average blood pressure
    * `s1`: Total serum cholesterol (tc)
    * `s2`: Low-density lipoproteins (ldl)
    * `s3`: High-density lipoproteins (hdl)
    * `s4`: Total cholesterol / HDL (tch)
    * `s5`: Log of serum triglycerides level (ltg)
    * `s6`: Blood sugar level (glu)

* **Target Variable:**
    * `target`: A quantitative measure of disease progression one year after the baseline.

**Note:** All feature variables have been mean-centered and scaled for standardized analysis.

## 3. Project Workflow

The project follows a structured data science methodology:

1.  **Data Loading and Exploratory Data Analysis (EDA):** The dataset was loaded and analyzed to understand variable distributions and relationships. EDA revealed a strong positive correlation between `bmi` and the `target` variable.

2.  **Feature Selection:** To build a simple yet robust model, **Lasso Regression** was used for feature selection. This technique effectively identified the most influential predictors by shrinking the coefficients of less important variables to zero. The analysis highlighted the following three features as the most significant:
    * `bmi`
    * `s5` (log of serum triglycerides)
    * `bp` (average blood pressure)

3.  **Model Building:** A **Linear Regression** model was trained using only the three selected features (`bmi`, `s5`, `bp`).

4.  **Model Evaluation:** The model's performance was evaluated on a held-out test set using two key regression metrics:
    * **Mean Squared Error (MSE):** Measures the average squared difference between the estimated values and the actual value.
    * **R-squared (R²):** Represents the proportion of the variance for the target variable that's explained by the model.

5.  **Model Comparison:** To validate the model choice, its performance was compared against other algorithms (Ridge, Lasso, and RandomForestRegressor) trained on the full feature set. The selected-feature Linear Regression model demonstrated the best performance.

6.  **Model Export:** The final trained model was saved to a file (`diabetes_model.pkl`) using `pickle` for easy deployment and future use.

## 4. Results

The final Linear Regression model achieved the following performance on the test data:

* **Mean Squared Error (MSE):** `2891.04`
* **R-squared (R²):** `0.45`

The R² score of 0.45 indicates that our model can explain approximately **45% of the variance** in diabetes progression using just three key features. This result establishes a solid and interpretable baseline for predictive analysis in this context.

## 5. Technologies Used

* **Python**
* **Scikit-learn:** For data splitting, modeling, and evaluation.
* **Pandas:** For data manipulation and analysis.
* **Matplotlib & Seaborn:** For data visualization.
* **Pickle:** For model serialization.

## 6. How to Run

1.  Clone this repository to your local machine.
2.  Ensure you have Python and the libraries listed above installed.
3.  Run the Jupyter Notebook `Progetto MedPredict_ Previsione della Progressione del Diabete.ipynb` to execute the full analysis, from data exploration to model training and evaluation.
4.  The final trained model is available in the `diabetes_model.pkl` file.
