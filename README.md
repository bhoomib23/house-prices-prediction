# House Prices Prediction

Predicting house sale prices using advanced regression techniques on the Kaggle House Prices competition.

**Kaggle Public Score:** 0.12353

---

## Project Overview

This project aims to predict the final sale price of residential homes in Ames, Iowa based on 79 explanatory variables describing various aspects of the houses.

---

## What I Did

- Performed Exploratory Data Analysis (EDA)
- Handled missing values intelligently (especially LotFrontage by Neighborhood)
- Created useful features:
  - TotalSF
  - TotalBath
  - HouseAge & RemodAge
  - HasGarage, HasBsmt, HasPool
- Applied log transformation on skewed numerical features
- Built a clean preprocessing pipeline
- Trained and compared multiple models:
  - Linear Regression
  - Ridge Regression
  - Lasso Regression
  - XGBoost
- Used 5-fold cross-validation
- Created a blended model (Ridge + Lasso + XGBoost)

---

## Best Model

- **Approach:** Blended model (Ridge + Lasso + XGBoost)
- **Public Leaderboard Score:** **0.12353**

---

## Key Techniques Used

- Feature Engineering
- Log transformation of target and skewed features
- Regularized linear models (Ridge & Lasso)
- Gradient Boosting (XGBoost)
- Model blending
- Proper cross-validation

---

## How to Run

1. Clone this repository
2. Open the notebook
3. Make sure required libraries are installed (`pandas`, `numpy`, `scikit-learn`, `xgboost`, `matplotlib`, `seaborn`)
4. Run all cells

---

## Key Learnings

- Proper missing value handling and feature engineering have a bigger impact than complex models
- Regularized linear models (Ridge/Lasso) performed very well on this dataset
- Blending different models improved the final score
- Log-transforming the target variable is essential for this problem

---

## Future Improvements

- More advanced feature engineering
- Target encoding for categorical variables
- Stacking instead of simple blending
- Hyperparameter tuning of XGBoost with Optuna
