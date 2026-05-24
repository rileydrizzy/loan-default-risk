# Loan Default Risk Prediction

About
- This project analyzes a credit risk dataset to build baseline models that predict whether a loan will default. It aims to demonstrate end-to-end steps: EDA, preprocessing, modeling, and evaluation, and to provide a reproducible starting point for improving risk prediction.

Contents
- `Loan_Default_Prediction.ipynb` — EDA, preprocessing, models, and evaluation

Quick start
1. Create a venv (optional) and install dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

2. Run the notebook:

```bash
jupyter notebook Loan_Default_Prediction.ipynb
```

Notes
- The notebook contains preprocessing and baseline models (logistic regression, random forest) with standard metrics (accuracy, precision, recall, F1, AUC).
