# House-price-prediction-with-Linear-Regression
A regression project predicting median home value (MEDV) from room count, neighborhood income level, school ratio, tax rate, and crime rate — includes RMSE/R² evaluation and a predicted-vs-actual plot.


A beginner-friendly regression project that predicts median home values in Boston-area
neighborhoods using **Linear Regression**. Built as an intro-to-ML exercise covering the full
workflow: feature selection, training, evaluation, and visualization.

## 📊 Project Overview

| | |
|---|---|
| **Problem type** | Regression (predicting a continuous number, not a category) |
| **Dataset** | Boston Housing dataset — 506 neighborhoods, 14 features |
| **Target** | `MEDV` — median home value (in $1000s) |
| **Model** | Linear Regression (scikit-learn) |
| **Train/test split** | 80% / 20% (404 / 102 rows) |

## 🔑 Features Used

Rather than guessing, features were chosen by checking which columns actually correlate most
strongly with home price:

| Feature | Meaning | Correlation with price |
|---|---|---|
| `RM` | Average number of rooms per dwelling | +0.70 |
| `LSTAT` | % of population considered "lower status" (income/education) | −0.74 |
| `PTRATIO` | Pupil-teacher ratio at local schools | −0.51 |
| `TAX` | Property tax rate per $10,000 | −0.47 |
| `CRIM` | Per-capita crime rate | −0.39 |

> **Note:** The original dataset also includes a `B` column derived from the proportion of Black
> residents per tract. It's a well-documented ethical problem with this 1970s dataset — scikit-learn
> removed it for the same reason — so it was deliberately excluded from the feature set here.

## 📈 Results

| Metric | Score | What it means |
|---|---|---|
| **R²** | 0.619 | The model explains ~62% of the variation in home prices |
| **RMSE** | 5.29 (~$5,290) | On average, predictions are off by about $5,290 |

**In plain English:** this model gets you a reasonable ballpark estimate of a home's value from
just 5 simple features, but it isn't precise enough to replace a real appraisal — the remaining
~38% of price variation comes from things the model doesn't see, like exact condition, renovations,
or specific location within a neighborhood.

### Predicted vs. Actual Prices


Most predictions cluster tightly around the "perfect prediction" line. The model tends to
underpredict the most expensive homes — a common limitation of plain linear regression, since it
assumes price changes at a constant rate rather than accelerating for luxury properties.

## ▶️ How to Run

1. Clone this repo and make sure `boston.csv` is in the same folder as the notebook.
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook boston_regression.ipynb
   ```
4. Run all cells top to bottom.

## 🛠️ Built With

- [pandas](https://pandas.pydata.org/) – data loading and manipulation
- [scikit-learn](https://scikit-learn.org/) – model training and evaluation
- [matplotlib](https://matplotlib.org/) / [seaborn](https://seaborn.pydata.org/) – visualization

