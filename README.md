# Microsoft Stock Price Predictive Modelling

**Module:** 6BUIS017W CRM & CM with Business Intelligence  
**Student:** Azma Lahir (w2149496 / 20232855)

## Contents
- `w2149496_20232855_Task_1.ipynb` – Full Python notebook (Task A)
- `MSFT_5y_cleaned.csv` – Cleaned dataset used in the analysis

## Data Source
Daily Microsoft (MSFT) Adjusted Close prices downloaded from Yahoo Finance using the `yfinance` library on 15 December 2026.  
Date range: 15 December 2021 to 14 December 2026.

## How to Run
1. Open the `.ipynb` file in Jupyter Notebook / VS Code / Google Colab.
2. Ensure the following packages are installed: pandas, numpy, scikit-learn, matplotlib, yfinance.
3. Run all cells in order.

## Notes
- Random seed is set to 42.
- Chronological 80/20 train-test split is used.
- Both Linear Regression and Random Forest are compared against a simple baseline (today’s price = tomorrow’s price).
