# Statistical Inference and Wage Inequality in the United States

### A Survey-Weighted Analysis of the 2024 American Community Survey

**Independent Statistical Research Project | Python · Regression Analysis · Survey Sampling · Statistical Inference**

## Project Overview

This project investigates the association between educational attainment and annual wage income in the United States using the **2024 American Community Survey (ACS) 1-Year Public Use Microdata Sample**.

The analysis uses **1,270,438 observations** from wage earners aged 25–64 and combines exploratory data analysis, survey-weighted regression, design-based statistical inference, model diagnostics, and robustness checks.

The primary objective is to estimate educational wage differences while accounting for demographic, occupational, and geographic characteristics.

**[Read the Full Research Report](reports/Statistical_Inference_Wage_Inequality.pdf)**

## Research Methodology

- **Data Preparation:** Processed and validated ACS person-level microdata.
- **Exploratory Analysis:** Examined wage distributions and survey-weighted educational wage differences.
- **Regression Modeling:** Estimated progressively adjusted log wage models using survey-weighted least squares.
- **Statistical Inference:** Calculated standard errors and 95% confidence intervals using 80 ACS replicate weights and successive difference replication (SDR).
- **Model Diagnostics:** Examined residual distributions, heteroskedasticity, and multicollinearity.
- **Robustness Checks:** Evaluated working-time controls, full-time year-round employment restrictions, and wage winsorization.

## Key Findings

In the fully adjusted regression model, compared with high school/GED graduates:

| Education Level | Adjusted Wage Difference | 95% Confidence Interval |
|---|---:|---|
| Less than High School | -17.42% | [-18.40%, -16.42%] |
| Some College, No Degree | +9.70% | [9.01%, 10.39%] |
| Associate's Degree | +16.00% | [15.00%, 17.01%] |
| Bachelor's Degree | **+48.52%** | [47.52%, 49.52%] |
| Graduate / Professional Degree | **+87.27%** | [85.75%, 88.79%] |

The final model achieves a weighted R² of **0.2593**.

All five non-reference educational coefficients are statistically significant in individual SDR-based tests (p < 0.001).

### Adjusted Educational Wage Differences

![Adjusted Educational Wage Differences](figures/final_regression_coefficient_plot.png)

### Survey-Weighted Mean Wages by Education

![Survey-Weighted Mean Wages](figures/wage_by_education_95ci.png)

## Robustness Analysis

| Model Specification | Bachelor's Degree | Graduate / Professional Degree |
|---|---:|---:|
| Baseline Model | +48.52% | +87.27% |
| Working-Time Controls | +44.09% | +77.06% |
| Full-Time Year-Round | +46.90% | +82.43% |
| Winsorized Wage | +47.52% | +85.32% |

The positive associations persist across these alternative specifications.

**Interpretation:** These findings represent conditional statistical associations, not causal effects of education on earnings.

## Tools and Technologies

**Language:** Python

**Data Analysis:** pandas, NumPy, SciPy

**Statistical Methods:** Weighted Least Squares, Survey Replicate Weights, SDR Variance Estimation, Confidence Intervals, Regression Diagnostics

**Visualization:** Matplotlib

**Development Environment:** Jupyter Notebook

## Data Source

U.S. Census Bureau — 2024 American Community Survey, 1-Year Public Use Microdata Sample.

https://www.census.gov/programs-surveys/acs/microdata/access/2024.html

The original ACS microdata are available from the U.S. Census Bureau. Large raw datasets are not included in this repository.

## Research Limitations

This study uses observational cross-sectional data and is restricted to individuals with positive wage income. Unobserved confounding, employment selection, and differences in working time limit causal interpretation.

The SDR confidence intervals for the winsorized model are conditional on fixed estimated wage cutoffs.

## Author

Baichuan She

University of Toronto — Mathematics and Economics
