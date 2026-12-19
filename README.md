# 🎾 WTA Tennis Data Science Project
### From Raw Data to Predictive Insights

## 📌 Project Overview
This project applies the complete Data Science workflow to Women's Tennis Association (WTA) match data. It transforms raw tennis data into meaningful insights through data cleaning, exploratory data analysis, visualization, feature engineering, and Machine Learning.

## 🎯 Project Objectives
- Identify and handle data quality issues.
- Clean and preprocess the original dataset.
- Apply data transformation and feature engineering techniques.
- Explore tennis match patterns through statistical analysis.
- Build and evaluate Machine Learning models.
- Develop an interactive classification threshold demo.
- Create a user-friendly GUI for model predictions.

## 📂 Project Structure

```text
WTA-Tennis-Data-Science-Project/
│
├── WTA.ipynb
├── original_dataset.csv
├── modified_dataset.csv
├── cleaned_dataset.csv
├── classification_threshold_demo.html
│
├── linear_regression.pkl
├── logistic_regression.pkl
├── decision_tree_classifier.pkl
│
└── README.md
```

**Note:** The Random Forest Regressor model is approximately 147 MB and is not included in this repository because of GitHub's file size limitations.

## 🧹 Data Preparation
The project includes:
- Data quality assessment.
- Missing values handling.
- Duplicate removal.
- Invalid values correction.
- Data type conversion.
- Feature engineering.
- Categorical encoding.
- Feature scaling.

## 📊 Exploratory Data Analysis
Five different visualizations were created:
1. Winner Age Distribution.
2. Matches by Surface.
3. Winner Ranking vs. Loser Ranking.
4. Winner Age Boxplot.
5. Numerical Features Correlation Heatmap.

## 🤖 Machine Learning Models

### Regression
**Target:** `winner_rank_points`

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 1035.07 | 1573.84 | 0.155 |
| Random Forest Regressor | 721.85 | 1170.89 | 0.532 |

### Classification
**Target:** Whether the winner has a better ranking than the loser.

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.45% | 72.30% | 89.60% | 80.03% |
| Decision Tree Classifier | 73.03% | 79.19% | 80.30% | 79.74% |

## ⭐ Bonus Features
- Interactive Classification Threshold Demo.
- Saving trained Machine Learning models using Joblib.
- Graphical User Interface (GUI) for regression and classification predictions.

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Gradio
- Google Colab

## 📈 Key Findings
- Random Forest Regressor achieved better regression performance than Linear Regression.
- Decision Tree achieved higher classification accuracy and precision.
- Logistic Regression achieved higher recall.
- Feature engineering and preprocessing helped prepare the dataset for predictive modeling.

## ⚠️ Limitations
The classification task evaluates ranking relationships between completed matches. It is not designed to predict the winner of future tennis matches.

## 👩‍💻 Project Deliverables
This repository contains the notebook, datasets, saved models, and interactive demo used throughout the project.

---
**Project:** From Raw Data to Predictive Insights  
**Domain:** Sports Analytics – Women's Tennis (WTA)
