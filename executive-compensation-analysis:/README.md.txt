# Executive Compensation and Firm Performance Analysis

This repository contains the research project for the **Business Analytics Project (BUSI1783)** at the **University of Greenwich**.  
The study investigates the relationship between **executive compensation structures** (salary, bonuses, stock options, RSUs, and equity incentives) and **firm performance** (ROE, EPS, stock returns, and revenue growth) using **panel regression** techniques.


## Data Source

The dataset used in this project is based on **secondary financial data** obtained from two established academic databases:

- **ExecuComp** → Executive compensation variables (base salary, annual bonus, stock options, restricted stock units, and total equity-based pay).  
- **Compustat** → Firm-level financial and accounting measures (ROE, EPS, revenue, leverage, firm size, and other performance indicators).  

The **final dataset** represents a **balanced panel of 50 publicly listed U.S. firms** observed over **10 years (2010–2019)**, producing **500 firm-year observations** in total.

To comply with academic confidentiality and GitHub storage limits, the repository provides an **anonymised extract**:

`/data/execucomp_compustat_extract.csv`  


## Repository Structure

README.md → Project overview and instructions  
analysis.ipynb → Jupyter Notebook with all regression models & plots  
data_dictionary.md → Documentation of all variables used  

~ data/
- execucomp_compustat_extract.csv → Anonymised dataset extract

~ figures/ → Plots and visualisations  
- figure_5_1.png → Trends in CEO pay components  
- figure_5_2.png → Equity incentives vs ROE  
- figure_5_3.png → Non-linear pay-performance effect  

~ outputs/ → Regression outputs  
- regression_summary.txt → Summary of regression results  
- vif_results.csv → Variance Inflation Factor scores  


## Methodology Summary

The analysis applies **panel data econometrics** using both **Fixed Effects (FE)** and **Random Effects (RE)** regression models, with robustness tests including the **Hausman test**, **VIF diagnostics**, and **heteroskedasticity corrections**.

**Research Workflow:**
1. Data cleaning, merging, and validation (ExecuComp + Compustat).  
2. Creation of derived variables — lagged variables and squared equity term.  
3. Winsorisation at 1st and 99th percentiles to handle outliers.  
4. Model estimation using the `linearmodels` package (PanelOLS).  
5. Robustness checks and diagnostic testing.  
6. Export of results and figures for interpretation.

All steps are fully documented in `analysis.ipynb`.


## Dependencies

The analysis was conducted in **Python 3.10+** using the following libraries:  
  
- `pandas` (data handling)  
- `numpy` (numerical computing)  
- `matplotlib` (visualisation)  
- `statsmodels` (regression analysis)  
- `linearmodels` (panel data econometrics)  

Install all dependencies with:  

```bash
pip install pandas numpy matplotlib seaborn statsmodels linearmodels

