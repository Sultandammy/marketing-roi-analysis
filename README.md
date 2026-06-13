# Marketing ROI Analysis Using Simple Linear Regression

This project analyzes marketing spending data to determine which advertising channel has the strongest impact on Sales.

Using Simple Linear Regression, the project evaluates the relationship between marketing investment and revenue generation, validates model assumptions, and provides data-driven budget allocation recommendations.

## Objectives

- Clean and prepare marketing data
- Perform exploratory data analysis
- Identify the strongest predictor of Sales
- Build an OLS regression model
- Validate regression assumptions
- Interpret business implications
- Recommend optimal marketing budget allocation

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Jupyter Notebook

## Installation

Clone the repository:

git clone <your_repo_url>

Install dependencies:

pip install pandas numpy matplotlib seaborn statsmodels

## Dataset

The dataset contains advertising spending across multiple marketing channels:

- TV
- Radio
- Social Media

Target variable:
- Sales

## Key Findings

- TV advertising showed the strongest correlation with Sales (r = 0.9995).
- The regression model achieved an R² of 0.999.
- TV advertising was statistically significant (p < 0.001).
- Every additional unit invested in TV advertising was associated with approximately 3.56 additional units of Sales.

## Regression Equation

Sales = -0.13 + 3.56(TV)

## Business Recommendation

TV advertising should receive priority in future marketing budget allocations.

The analysis demonstrated that TV advertising produced the strongest and most statistically reliable relationship with Sales, indicating the highest expected return on marketing investment.

