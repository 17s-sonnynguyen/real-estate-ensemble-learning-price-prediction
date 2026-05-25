# House Price Prediction Using Ensemble Learning Methods

## Project Overview

This project develops machine learning models to predict real estate sale prices using a large real estate transaction dataset containing over 1 million records.

The primary objective is to evaluate whether ensemble learning methods can improve prediction performance compared to a traditional regression model.

The following models were developed and compared:

- Linear Regression (Baseline)
- Random Forest Regressor
- Gradient Boosting Regressor
- XGBoost Regressor

Model performance was evaluated using Root Mean Squared Error (RMSE) and R² Score.

---

## Dataset

The dataset contains historical real estate transaction records with information such as:

- List Year
- Town
- Assessed Value
- Sale Amount
- Sales Ratio
- Property Type
- Residential Type
- Non Use Code

### Dataset Summary

| Metric | Value |
|----------|----------:|
| Number of Records | 1,097,629 |
| Number of Features | 14 |
| Records After Cleaning | 1,080,264 |
| Features Used for Modeling | 293 |

Target Variable:

- **Sale Amount**

---

## Project Structure

### 1. Problem Statement

The goal of this project is to predict house sale prices and determine whether ensemble learning methods outperform a traditional regression model.

### 2. Data Understanding

Exploratory analysis was conducted to understand:

- Dataset dimensions
- Data types
- Missing values
- Descriptive statistics
- Target variable distribution

### 3. Data Preprocessing

The following preprocessing steps were performed:

- Removed unnecessary columns
- Handled missing categorical values
- Removed unrealistic sale price values
- Encoded categorical variables using one-hot encoding
- Split data into training and testing sets

### 4. Modeling

Four regression models were trained:

1. Linear Regression
2. Random Forest Regressor
3. Gradient Boosting Regressor
4. XGBoost Regressor

### 5. Model Evaluation

Models were evaluated using:

- RMSE (Root Mean Squared Error)
- R² Score

### 6. Feature Importance

Feature importance was extracted from the best-performing Random Forest model to identify the variables most influential in predicting sale prices.

### 7. Conclusion

The performance of all models was compared to identify the most accurate approach for house price prediction.

---

## Results

| Model | RMSE | R² Score |
|---------|---------:|---------:|
| Random Forest | 29,317 | 0.995 |
| XGBoost | 52,420 | 0.985 |
| Gradient Boosting | 53,261 | 0.985 |
| Linear Regression | 328,798 | 0.420 |

### Best Model

**Random Forest Regressor**

Performance:

- RMSE: 29,317
- R² Score: 0.995

The Random Forest model achieved the lowest prediction error and the highest explanatory power among all models tested.

---

## Feature Importance

Top features identified by the Random Forest model:

| Feature | Importance (%) |
|----------|----------:|
| Assessed Value | 75.35% |
| Sales Ratio | 24.09% |
| Non Use Code_06 - Portion of Property | 0.15% |
| Town_New London | 0.13% |
| Town_Greenwich | 0.11% |

The results indicate that **Assessed Value** is the most influential variable in predicting real estate sale prices.

---

## Technologies Used

- Python
- JupyterLab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost

---

## How to Run

1. Clone this repository.

```bash
git clone <repository-url>
```

2. Install required packages.

```bash
pip install pandas numpy matplotlib scikit-learn xgboost
```

3. Open the notebook.

```bash
jupyter lab
```

4. Run all notebook cells sequentially.

---

## Key Findings

- Ensemble learning methods significantly outperformed Linear Regression.
- Random Forest achieved the best overall performance.
- Assessed Value and Sales Ratio were the dominant predictors of house sale prices.
- Ensemble models are highly effective for large-scale real estate price prediction tasks.

---

## Author

Data Science Project: House Price Prediction Using Ensemble Learning Methods