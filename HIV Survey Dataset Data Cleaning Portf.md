# HIV Survey Dataset Data Cleaning Portfolio

## Project Overview

This project demonstrates a complete data cleaning workflow using Python and Pandas.

A synthetic HIV survey dataset containing 2,001 observations was created with intentional data quality issues, including:
- Missing values  
- Duplicate records  
- Outliers  
- Inconsistent text formatting  

The objective was to identify, clean, validate, and document these issues while maintaining a reproducible workflow.

Workflow was as follows 
Raw Dataset
      ↓
Initial Data Quality Assessment
      ↓
Whitespace Standardization
      ↓
Missing Value Analysis
      ↓
Missing Value Imputation
      ↓
Duplicate Removal
      ↓
Post-Imputation Validation
      ↓
Outlier Detection & Treatment
      ↓
Final Data Quality Assessment
      ↓
Clean Dataset Export

Final Data Quality Assessment

| Metric            | Before  | After    |
| ----------------- | ------- | -------- |
| Missing values    | Present | None     |
| Duplicates        | 1       | 0        |
| Outliers          | Present | Capped   |
| Whitespace issues | Present | Resolved |

Key skills demonstrated python, pandas, data cleaning, data quality assessment, missing data handling, outlier detection, exploratory data analysis, reproducible reseacrh, automated profiling using ydata_profiling