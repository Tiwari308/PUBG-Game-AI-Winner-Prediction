# 🎮 PUBG Game AI - Winner Prediction

## Project Overview

This is a Machine Learning project developed as part of my Data Science learning journey at DataMites.

The main objective of this project is to predict a PUBG player's final placement percentage (`winPlacePerc`) using gameplay and match statistics.

I explored the dataset, performed data cleaning and analysis, prepared features, trained multiple Machine Learning models, and selected the best-performing model.

## 🎯 Project Objective

To build a regression model that predicts a player's final placement percentage based on their PUBG match statistics.

## 📊 Dataset Information

- Total original records: 4,446,966
- Original features: 29
- Target variable: `winPlacePerc`
- Problem type: Regression

The dataset contains information about player performance, including kills, damage, walking distance, boosts, weapons acquired, healing and other match statistics.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- XGBoost
- Joblib

## 🔍 Project Workflow

1. Data loading and understanding
2. Exploratory Data Analysis (EDA)
3. Data cleaning and preprocessing
4. Missing value and outlier analysis
5. Feature engineering
6. Feature selection
7. Match-based train-test splitting
8. Baseline model development
9. LightGBM model training
10. XGBoost model training
11. Model evaluation and comparison
12. Final model selection and saving

## 🤖 Machine Learning Models

I trained and evaluated three regression models:

- Dummy Regressor (Baseline)
- LightGBM Regressor
- XGBoost Regressor

## 📈 Model Performance

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline | 0.2679 | 0.3074 | -0.0000 |
| LightGBM | 0.0598 | 0.0835 | 0.9262 |
| XGBoost | 0.0584 | 0.0820 | 0.9288 |

### Best Model: XGBoost

XGBoost achieved the best performance among the models tested.

- MAE: 0.0584
- RMSE: 0.0820
- R² Score: 0.9288

## 📁 Project Structure

```text
Game AI - Winner Prediction/
│
├── dataset/
│   └── pubg.csv
│
├── notebooks/
│   └── Game_AI_Winner_Prediction.ipynb
│
├── models/
│   └── pubg_winner_prediction_model.pkl
│
├── reports/
│   ├── model_comparison.csv
│   └── final_project_report.md
│
└── README.md
```

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd "Game AI - Winner Prediction"
```

### 3. Create a virtual environment

```bash
python3 -m venv .venv
```

### 4. Activate the environment

```bash
source .venv/bin/activate
```

### 5. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn lightgbm xgboost joblib jupyter
```

### 6. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/Game_AI_Winner_Prediction.ipynb` and run the cells.

Make sure the dataset is available in the `dataset` folder.

## 💡 Conclusion

This project helped me understand the complete Machine Learning workflow, from data analysis and preprocessing to model training, evaluation and selection.

After comparing different models, XGBoost achieved the best results with an R² score of 0.9288.

The final model predicts PUBG player placement percentage using match statistics. It is designed for completed-match statistics, not live in-game winner prediction.

---

**Project:** PUBG Game AI - Winner Prediction  
**Project ID:** PRCP-1012-GameWinnerPred  
**Developed as part of:** DataMites Data Science Program