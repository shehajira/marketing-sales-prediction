# Marketing Sales Prediction and Campaign Analysis

## Project Overview

This project analyzes marketing campaign data to predict sales and evaluate the relationships between advertising expenditure, promotional discounts, customer engagement and market characteristics.

The objective is to support data-driven marketing decisions through exploratory data analysis, statistical modeling and machine learning.

## Business Objectives

- Predict sales using marketing and customer-related features.
- Analyze the relationships between TV, Social Media and Search Engine Marketing expenditure and sales.
- Evaluate discount effectiveness.
- Examine website traffic and conversion performance.
- Identify differences across product categories, regions and customer segments.
- Provide insights for marketing budget allocation and campaign optimization.

## Dataset

- Records: 2,500
- Original features: 9
- Target variable: Sales (USD)
- Problem type: Regression
- Source: Academic coursework dataset

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Project Methodology

1. Data Understanding and Quality Assessment
2. Exploratory Data Analysis
3. Data Cleaning and Preprocessing
4. Missing Value Imputation and One-Hot Encoding
5. Multiple Linear Regression
6. OLS Statistical Analysis
7. Model Evaluation
8. Multicollinearity Assessment
9. Business Insights and Recommendations

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Training R² | 0.9422 |
| Testing R² | 0.9507 |
| MAE | $5,082.92 |
| RMSE | $6,387.09 |

The model explains approximately 95.07% of the variation in test sales relative to a mean-prediction baseline. The training and testing scores show no obvious evidence of overfitting on the selected split.

## Key Findings

- Conversion Rate shows a strong positive association with Sales.
- Search Engine Marketing has the highest regression coefficient among the three advertising spending variables.
- Discount Offers show a positive conditional association with Sales.
- Website Traffic alone has limited predictive strength.
- Premium customers exhibit higher median Sales during exploratory analysis.
- All predictor VIF values are below 2, indicating no concerning multicollinearity.

## Business Recommendations

- Evaluate Search Engine Marketing through controlled budget allocation experiments.
- Investigate conversion optimization rather than focusing exclusively on website traffic.
- Assess discount effectiveness alongside profit margins.
- Test customer-segment-specific marketing strategies.

## Limitations

- Conversion Rate availability must be verified before using the model for future sales forecasting.
- Regression coefficients represent statistical associations rather than causal effects.
- Profitability and customer acquisition cost information are unavailable.
- Further validation is required before deploying the model on future campaign data.

## Conclusion

This project demonstrates an end-to-end data science workflow combining exploratory analysis, statistical interpretation, predictive modeling and business recommendations to support marketing campaign planning.