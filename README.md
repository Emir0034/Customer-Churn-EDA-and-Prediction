This project performs Exploratory Data Analysis (EDA) and builds machine learning models to predict customer churn (Exited = 1). The goal is to identify customers likely to leave and support proactive retention strategies.

## Dataset
- Source: Kaggle (Bank Customer Churn dataset)
- Target: `Exited` (binary classification)

## Data Preparation
- Missing value imputation (mode/median)
- Categorical encoding (OneHotEncoder)
- Numerical scaling (StandardScaler)
- Train-test split (`test_size=0.2`)

## Model Evaluation
- Logistic Regression
- KNN
- Decision Tree
- AdaBoost
- GradientBoosting
- LightGBM
- XGBoost
- KMeans

## Accuracy
|          Model         |  Score   |
|------------------------|----------|
| XGBoost                | 0.866183 |
| LightGBM               | 0.865183 |
| GradientBoosting       | 0.864932 |
| Decision Tree          | 0.857000 |
| AdaBoost(RandomSearch) | 0.855803 |
| AdaBoost (tuned)       | 0.849000 |
| AdaBoost               | 0.847000 |
| LogisticRegression     | 0.816500 |
| KNN                    | 0.583000 |
| KMeans (baseline)      | 0.562500 |

XGBoost achieved the best performance.

