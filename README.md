# Week 7: Introduction to Statistics for Data Science

## Project Overview
Statistical business analysis on `sales_data.csv` / `business_data.csv` (100 rows, 7 columns) and `customer_churn.csv` (500 rows, 9 columns) covering descriptive stats, normality tests, correlations, hypothesis tests, 95% confidence intervals, and OLS regression.

## Setup Instructions
1. Open Anaconda Prompt and navigate to the project folder.
2. Install packages: `pip install -r requirements.txt` (or use `conda install`).
3. Run `statistical_analysis.ipynb` in Jupyter Notebook or VS Code.

## Code Structure
- `statistical_analysis.ipynb`
- `business_data.csv`
- `sales_data.csv`
- `customer_churn.csv`
- `hypothesis_tests_results.txt`
- `statistical_report.pdf`
- `requirements.txt`
- `README.md`

## Technical Details & Testing Evidence
- Used Shapiro-Wilk normality test, Pearson correlation, Welch's t-test, one-way ANOVA, Chi-square test, 95% t-confidence intervals, and OLS regression (`statsmodels`).
- Validated zero missing values and `Quantity * Price == Total_Sales` across all 100 sales rows.

## Visual Documentation
Add screenshot `sales_overview.png` and notebook output screenshots here.