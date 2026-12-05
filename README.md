# Customer Profit Margin Analysis

## Project overview
A team analysis of what drives profit margin in a company's transaction data across two fiscal years. The project cleans and transforms a large transaction file, explores margin, product, customer and retention patterns, tests three business hypotheses and fits a regression on operational and sales factors.

Built for BUSA8000 Techniques in Business Analytics (Master of Business Analytics, Macquarie University). Group 4, five members.

**My contribution:** I coordinated the project overall. I led the data cleaning and exploratory data analysis and the exploratory insights and visualisations, and I co-led the multiple linear regression and inference. I also assisted with the two-sample tests on sub-sample differences and with preparing the presentation.

## Tools and stack
Python (pandas, NumPy, Matplotlib, SciPy and statsmodels). The analysis covers about 1.86 million transaction rows for FY2023 and FY2024.

## What the analysis covers
- **Cleaning.** Missing value checks, outlier treatment and fixing skewed distributions.
- **Exploration.** Monthly profit margin by year, margin and quantity by item type, top 10 customers by sales and customer retention.
- **Hypothesis tests.** Margin in 2023 against 2024, sales value with and without discounts, and margin for returning against new customers.
- **Regression.** An OLS model of profit margin on operational and sales factors.

## Key results
- 86.6% of customers were retained from FY2023 to FY2024.
- Mean profit margin was not significantly different between years. The test was borderline (p = 0.051), so the team did not reject the null at the 5% level.
- Returning and new customers had similar margins in 2024 (p = 0.45), so winning new customers did not dilute profitability.
- Discounted transactions had higher mean total sales than non-discounted ones, which the team read as discounting driving sales volume at some cost to margin.
- A few item types account for most of the quantity sold, and margins differ strongly between item types.

## Limitations
The regression explained almost none of the variation in transaction-level margin (R-squared of 0.000), so the operational and sales factors tested do not predict margin on their own. The transaction data has heavy outliers, which is why the team treated skewness before testing.

## How to navigate
- `profit_margin_analysis.ipynb` runs from cleaning through exploration, hypothesis tests and regression.

## Data
The transaction files are large and supplied by the unit, so they are not included.
