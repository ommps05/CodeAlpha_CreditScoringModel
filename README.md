# Credit Scoring Model

This project builds a machine learning model to predict whether a loan applicant is creditworthy or high-risk, using the German Credit dataset.

## About

The dataset contains 1,000 applicants with features like age, job, housing, savings, checking account status, credit amount, loan duration, and purpose. The target is `Risk`, labeled as good (creditworthy) or bad (risky).

Two models were trained and compared:
- Logistic Regression
- Random Forest

## Steps

1. Explored the data and checked for missing values
2. Cleaned missing values and encoded the target (good = 0, bad = 1)
3. One-hot encoded categorical features
4. Split data into train/test sets (80/20) and scaled features
5. Trained both models and evaluated them
6. Compared results using ROC curves and confusion matrices
7. Checked which features mattered most using Random Forest's feature importance

## Results

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---|---|---|---|---|
| Logistic Regression | 0.70 | 0.50 | 0.73 | 0.59 | 0.76 |
| Random Forest | 0.74 | 0.56 | 0.67 | 0.61 | 0.78 |

Random Forest performed slightly better overall. Checking account status, credit amount, and loan duration were the most important features for predicting risk.

## Tech Used

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn

## Dataset

[German Credit Data with Risk](https://www.kaggle.com/datasets/kabure/german-credit-data-with-risk) (Kaggle)

## How to Run

1. Clone this repo
2. Install requirements: `pip install numpy pandas matplotlib seaborn scikit-learn`
3. Download the dataset from Kaggle and place it in the project folder
4. Open `codealpha-creditscoringmodel.ipynb` in Jupyter Notebook and run the cells

Author
Omm Prakash Sahoo
