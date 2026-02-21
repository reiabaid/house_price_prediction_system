# House Price Prediction System

An end-to-end Machine Learning regression project built using the California Housing dataset.  
This project demonstrates data preprocessing, feature engineering, model comparison, hyperparameter tuning, and model evaluation using Scikit-learn.

---

## Project Overview

The goal of this project is to predict house prices based on various housing features such as median income, house age, number of rooms, population, and geographical location.

The project follows a structured ML workflow:
- Data exploration and visualization
- Feature engineering
- Data preprocessing
- Model training and comparison
- Hyperparameter tuning
- Model evaluation and interpretation

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset

- **Dataset Used:** California Housing Dataset  
- Loaded using: `sklearn.datasets.fetch_california_housing()`
- Target Variable: Median House Price

---

## Exploratory Data Analysis (EDA)

- Generated statistical summaries
- Visualized feature distributions using histograms
- Created correlation heatmap to understand relationships between variables

---

## Feature Engineering

Created additional domain-driven features:
- `Rooms_per_Household`
- `Bedrooms_per_Room`
- `Population_per_Household`

Applied **log transformation** to the target variable to reduce skewness and improve model performance.

---

## Model Building

### 1. Linear Regression
- Implemented using Scikit-learn Pipeline
- Applied StandardScaler for feature normalization
- Evaluated using R² and MAE
- Performed 5-fold cross-validation

### 2. Random Forest Regressor
- Used GridSearchCV for hyperparameter tuning
- Tuned parameters:
  - `n_estimators`
  - `max_depth`
  - `min_samples_split`
- Selected best model based on cross-validation R² score

---

## Model Evaluation

Models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Cross-validation score
- Learning curves (to detect overfitting)
- Residual plots
- Feature importance analysis

---

##  Key Insights

- Feature engineering improved predictive performance.
- Log transformation reduced bias in price predictions.
- Random Forest outperformed Linear Regression after hyperparameter tuning.
- Feature importance analysis revealed key drivers of house prices.

