# ISLP — Statistical Learning & Predictive Modeling Labs

A comprehensive collection of applied exercises from [*An Introduction to Statistical Learning with Applications in Python*](https://www.statlearning.com/) (ISLP). Each chapter covers a core statistical or machine learning method, applied to real-world datasets with full exploratory analysis, model fitting, and interpretation.

---

## Table of Contents

- [Overview](#overview)
- [Datasets](#datasets)
- [Chapter Summaries](#chapter-summaries)
  - [Chapter 2 — Exploratory Data Analysis](#chapter-2--exploratory-data-analysis)
  - [Chapter 3 — Linear Regression](#chapter-3--linear-regression)
  - [Chapter 4 — Classification](#chapter-4--classification)
  - [Chapter 6 — Model Selection & Regularization](#chapter-6--model-selection--regularization)
  - [Chapter 8 — Tree-Based Methods](#chapter-8--tree-based-methods)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Results Highlights](#results-highlights)
- [License](#license)

---

## Overview

This project walks through key machine learning and statistical methods by solving textbook exercises on real datasets. Topics range from basic EDA and linear regression to logistic regression, regularization (Lasso/Ridge), decision trees, boosting, and Bayesian Additive Regression Trees (BART).

The goal is to build a practical understanding of when and how to apply each technique, interpret model outputs, and compare methods on predictive performance.

---

## Datasets

| Dataset | Source | Description |
|---------|--------|-------------|
| **Boston** | ISLP library | 506 suburbs of Boston — housing values and neighborhood characteristics (crime rate, rooms, tax, etc.) |
| **Weekly** | ISLP library | Weekly S&P 500 stock return data (1990–2010) with lag features and trading volume |
| **Caravan** | ISLP library | Insurance company dataset — 5,822 customer records with 85 demographic features, predicting caravan policy purchase |
| **Austin Houses** | External CSV | Austin, TX real estate listings with price, square footage, bedrooms, bathrooms, and geolocation |

> **Note:** Boston, Weekly, and Caravan are loaded directly via the `ISLP` Python library. Only `austinhouses.csv` needs to be placed in the `data/` directory.

---

## Chapter Summaries

### Chapter 2 — Exploratory Data Analysis

**Dataset:** Boston Housing

- Pairwise scatterplots to explore predictor relationships
- Identified predictors correlated with per capita crime rate (`lstat`, `dis`, `rad`)
- Analyzed suburbs with extreme crime rates, tax rates, and pupil-teacher ratios
- Profiled high-value neighborhoods (≥ 8 rooms): lower crime, lower `lstat`, higher median home value

### Chapter 3 — Linear Regression

**Dataset:** Boston Housing

- Simple linear regression of each predictor against `crim` (per capita crime)
- Multiple linear regression with all predictors — identified `zn`, `dis`, `rad`, `medv` as significant
- Compared univariate vs. multivariate coefficient estimates
- Explored non-linear (cubic) fits and compared R² improvements

### Chapter 4 — Classification

**Datasets:** Weekly Stock Returns, Boston Housing (logistic context)

- Derived logistic regression probabilities from scratch using coefficient vectors
- Solved for decision boundaries algebraically
- Fit logistic regression on Weekly data to predict market direction
- Confusion matrix analysis — model correctly predicts "Up" weeks but struggles with "Down"
- Train/test split (1990–2008 train, 2009–2010 test) using only `Lag2` as predictor

### Chapter 6 — Model Selection & Regularization

**Dataset:** Boston Housing

- Best Subset Selection (via `l0bnb`) to find optimal predictor subsets for `crim`
- Lasso and Ridge Regression with standardized features
- Compared models on cross-validated performance

### Chapter 8 — Tree-Based Methods

**Datasets:** Austin Houses, Caravan Insurance

- **Austin Houses (Q8):** Regression tree and pruning for log-transformed house prices using geographic and structural features; Bayesian Additive Regression Trees (BART) via PyMC-BART
- **Caravan Insurance (Q11):** Gradient Boosting (GBM) for binary classification of insurance purchase; evaluated with confusion matrix on held-out test set

---

## Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3 |
| Data | pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Statistical Modeling | statsmodels |
| Machine Learning | scikit-learn |
| Bayesian Methods | PyMC, PyMC-BART |
| Subset Selection | l0bnb |
| Textbook Utilities | ISLP |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/ISLP-Statistical-Learning-Labs.git
cd ISLP-Statistical-Learning-Labs
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook notebooks/ML_Assignment.ipynb
```

---

## Project Structure

```
ISLP-Statistical-Learning-Labs/
│
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
│
├── notebooks/
│   └── ML_Assignment.ipynb
│
├── data/
│   ├── austinhouses.csv
│   └── README.md
│
└── images/
    └── Q6b.jpeg
```

---

## Results Highlights

- **Crime prediction (Ch. 3):** Multiple regression rejects the null hypothesis for `medv`, `rad`, `dis`, and `zn` — distance to employment centers and highway accessibility are the strongest crime predictors.
- **Market direction (Ch. 4):** Logistic regression using `Lag2` alone achieves ~62% test accuracy on held-out 2009–2010 weekly data, outperforming the full-predictor model.
- **Austin housing (Ch. 8):** Log-price regression trees capture non-linear geographic pricing patterns; BART provides uncertainty quantification over point estimates.
- **Insurance purchase (Ch. 8):** Boosting on the Caravan dataset improves identification of rare purchasers over baseline logistic regression.

---

## License

This project is released under the [MIT License](LICENSE).

---

> **Acknowledgment:** Exercises are from *An Introduction to Statistical Learning with Applications in Python* by James, Witten, Hastie, and Tibshakaran (2023). Datasets are provided through the ISLP Python library.