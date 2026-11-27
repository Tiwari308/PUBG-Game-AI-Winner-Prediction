# PUBG Game Winner Prediction
## Data Science Capstone Project

### 1. Project Objective
The objective of this project is to build a Machine Learning regression
model that predicts a player's final placement percentage (winPlacePerc)
using PUBG match statistics.

### 2. Dataset Overview
- Original dataset: 4,446,966 records
- Features: Player gameplay and match statistics
- Target variable: winPlacePerc
- Problem type: Regression

### 3. Data Cleaning and Preparation
- Checked missing values and duplicate records.
- Removed the record with a missing target value.
- Investigated unusual values and outliers.
- Preserved rankPoints = -1 as a special value.
- Created rankPoints_unavailable feature.
- Excluded player and match identifiers from model training.
- Used match-based train-test splitting to prevent match leakage.

### 4. Exploratory Data Analysis
Explored player performance, survival, combat statistics,
match types, group sizes, distributions and feature correlations.

Important correlations with the target included:
- walkDistance: 0.8111
- boosts: 0.6349
- weaponsAcquired: 0.5865
- damageDealt: 0.4416
- kills: 0.4221

### 5. Machine Learning Models
The following regression models were trained and evaluated:
- Dummy Regressor (Baseline)
- LightGBM Regressor
- XGBoost Regressor

### 6. Model Performance

| Model | MAE | RMSE | R2 Score |
|---|---:|---:|---:|
| Baseline | 0.2679 | 0.3074 | -0.0000 |
| LightGBM | 0.0598 | 0.0835 | 0.9262 |
| XGBoost | 0.0584 | 0.0820 | 0.9288 |

### 7. Final Model Selection
XGBoost was selected as the final model because it achieved
the lowest MAE and RMSE and the highest R2 score.

Final performance:
- MAE: 0.0584
- RMSE: 0.0820
- R2 Score: 0.9288

### 8. Model Files
- Saved model: models/pubg_winner_prediction_model.pkl
- Model comparison: reports/model_comparison.csv

### 9. Conclusion
The project successfully developed a Machine Learning regression
model to predict PUBG player placement percentage from match statistics.

XGBoost performed better than the baseline and LightGBM models
on the test dataset.

The model uses match statistics to estimate final placement.
It is not designed for live, in-game winner prediction.