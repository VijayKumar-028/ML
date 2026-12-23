# Machine Learning – Regression

This folder contains my hands-on practice with Regression algorithms as part of my Machine Learning learning journey.

The practicals are implemented using Python, Scikit-learn, Pandas, NumPy, and Matplotlib in Google Colab.

**Dataset:** California Housing Dataset and custom synthetic datasets.

## Algorithms and Experiments

### 1. Simple Linear Regression
- Used median income as the input feature to predict median house value.
- Trained the model using an 80:20 train-test split.
- Understood how the model learns the slope and intercept.
- Generated predictions and evaluated model performance.

**Results:**
- MAE: 62,990.87
- MSE: 7,091,157,771.77
- R² Score: 0.4589

**Observation:** Median income alone could explain approximately 45.89% of the variation in house values.

### 2. Multiple Linear Regression
- Used five input features to predict median house value:
  - Median income
  - Housing median age
  - Total rooms
  - Population
  - Households
- Examined the learned coefficients and intercept.
- Compared its performance with Simple Linear Regression.

**Results:**
- MAE: 56,722.43
- MSE: 5,909,928,044.70
- RMSE: 76,876.06
- R² Score: 0.5490

**Observation:** Using multiple features improved prediction performance. The model explained approximately 54.90% of the variation in house values.

### 3. Polynomial Regression
- Used PolynomialFeatures to transform input features into polynomial features.
- Experimented with degree-2 polynomial transformation.
- Compared Linear Regression and Polynomial Regression using synthetic and California Housing datasets.
- Understood how polynomial features help capture curved relationships.

**Synthetic Dataset Experiment:**
- Used a dataset following the relationship y = x² + 2.
- Polynomial Regression achieved an R² score of 1.0.
- MSE was approximately zero.

**California Housing Experiment:**

| Metric | Linear Regression | Polynomial Regression |
|---|---:|---:|
| MAE | 62,990.87 | 62,829.16 |
| MSE | 7,091,157,771.77 | 7,032,732,680.93 |
| R² Score | 0.4589 | 0.4633 |

**Observation:** Polynomial Regression provided a slight improvement over Linear Regression. However, a single polynomial feature could not capture the complexity of real-world housing prices.

## Concepts Learned

- Training and testing datasets
- Model predictions and residuals
- Regression evaluation metrics: MAE, MSE, RMSE and R²
- Feature transformation
- Model comparison
- Underfitting and overfitting
- Generalization to unseen data

## Tools and Technologies

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

**Purpose:** To understand how regression algorithms work, experiment with different models, evaluate their performance, and develop practical Machine Learning skills.

*Currently learning and updating this repository as I progress.*
