# 🏥 Insurance Price Prediction

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-yellowgreen)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient_Boosting-red)

<img width="847" height="442" alt="Project Visual" src="https://github.com/user-attachments/assets/4c22ec5f-a83f-460a-acd6-0568f1a4b47a" />

## 📖 Introduction
Insurance companies cover a wide range of health and property-related costs, including medical expenditures, property damage, and financial losses. Traditionally, computing insurance rates requires significant manual labor and effort to fit ever-complicating data.

Insurance firms must have a consistent method to forecast healthcare costs and guarantee their profitability if they are to survive. **Our aim is to design a machine learning model that forecasts the medical charges billed by health insurance companies**, thereby guiding premium rates and maintaining profitability.

## 📍 Objectives
Develop an optimized machine learning model to accurately predict individual insurance costs. This enables insurers to:
* Set fair and accurate premiums.
* Improve overall risk assessment.
* Enhance customer satisfaction by providing personalized pricing based on individual risk factors.

## 📊 The Dataset
The dataset contains historical records of over 1,300 insured customers, detailing their personal attributes, lifestyle choices, and billed insurance charges.

### Features
* **`Age`**: Age of the primary beneficiary.
* **`Sex`**: Gender of the primary beneficiary (Male/Female).
* **`BMI`**: Body Mass Index of the primary beneficiary, providing an understanding of body weights that are relatively high or low relative to height (kg / m²).
* **`Children`**: Number of children/dependents covered by the health insurance.
* **`Smoker`**: Smoking status of the primary beneficiary (Yes/No).
* **`Region`**: The beneficiary's residential area in the US (northeast, southeast, southwest, northwest).
* **`Charges`**: *(Target Variable)* Individual medical costs billed by health insurance.

## 🛠️ Tech Stack & Tools

* **Environment**: Python, Jupyter Notebook
* **Machine Learning**: Scikit-Learn, XGBoost, Scikit-Optimize (Skopt)
* **Data Manipulation & Math**: Pandas, NumPy, SciPy
* **Techniques Used**: Linear Regression, XGBoost, Box-Cox Transformation, Recursive Feature Elimination (RFE), BayesSearchCV, Sklearn Pipelines, Statistical Analysis (Chi-Squared, ANOVA), EDA, Q-Q Plots.

### Installation
To run this project locally, install the required libraries:
```bash
pip install pandas numpy scikit-learn xgboost scipy scikit-optimize
```

## 🚀 Project Workflow

### 1. Data Preparation
* Imported essential libraries for data manipulation and visualization.
* Cleaned the dataset to handle missing values, correct data types, and remove duplicate or inconsistent entries.

### 2. Exploratory Data Analysis (EDA)
Conducted thorough EDA to uncover underlying patterns and statistical relationships:
* **Distribution Analysis:** Analyzed feature spreads and central tendencies.
* **Univariate & Bivariate Analysis:** Examined individual features and feature pairs in relation to the target variable (`Charges`).
* **Collinearity & Correlation:**
  * Plotted correlation matrices for numerical columns to identify multicollinearity.
  * Performed **Chi-Squared tests** for categorical feature collinearity.
  * Conducted **ANOVA tests** to evaluate relationships between mixed categorical and numerical features against the target.

### 3. Baseline Linear Model
Constructed an interpretable baseline model using Linear Regression:
* **Preprocessing:** Applied One-Hot Encoding for categorical variables and scaled numerical data.
* **Data Transformation:** Normalized data distributions to meet model assumptions.
* **Assumption Validation:** Rigorously checked for linearity, independence, homoscedasticity (constant variance in residuals), and normality of residuals.
* **Evaluation:** Assessed initial performance using R-squared and Mean Squared Error (MSE).

### 4. Advanced Modeling: XGBoost Regressor
To capture complex, non-linear relationships, an advanced gradient boosting model was implemented:
* **Pipelines:** Built streamlined workflows using Sklearn’s Pipeline operator for consistent data preprocessing and model training.
* **Hyperparameter Tuning:** Implemented **BayesSearchCV** (Bayesian Optimization) to intelligently and efficiently fine-tune the XGBoost hyperparameters.
* **Feature Selection:** Utilized Recursive Feature Elimination (RFE) to identify the most impactful predictors.

### 5. Model Comparison & Conclusion
The performance of the baseline Linear Regression model and the optimized XGBoost Regressor were compared, primarily utilizing **Root Mean Square Error (RMSE)**. 

🏆 **Result:** The XGBoost Regressor, combined with Bayesian hyperparameter optimization and Box-Cox data transformations, significantly outperformed the baseline Linear Regression model in predictive accuracy and error reduction.

---
### *Thank you for visiting my repository! Feel free to reach out or open an issue if you have any questions.*