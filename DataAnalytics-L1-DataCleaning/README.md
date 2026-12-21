# Retail Sales Data Cleaning

## Project Overview
This project focuses on cleaning, standardizing, and preparing a Retail Sales dataset using Python and Pandas as part of the **Oasis Infobyte Internship Program (OIBSIP)** under the Data Analytics track.

The objective is to improve data quality, identify inconsistencies, handle missing values, and prepare the dataset for further analysis.

## Dataset Information

| Description | Details |
|---|---|
| Original Records | 3,060 |
| Final Records | 3,000 |
| Original Columns | 8 |
| Final Columns | 10 |

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Process
1. Dataset inspection and exploration
2. Duplicate record identification and removal
3. Missing value analysis and handling
4. Quantity validation and issue classification
5. UnitPrice conversion and outlier detection using the IQR method
6. Category standardization
7. City standardization
8. Payment mode validation
9. Date format conversion
10. Final data validation

## Final Results
- Removed 60 duplicate rows from the original dataset.
- No duplicate records remain in the cleaned dataset.
- Retained 90 missing Quantity values for further review.
- Retained 90 missing UnitPrice values for further review.
- Labelled missing categorical values as `Unknown`.
- Flagged 36 UnitPrice outliers for review.

## Project Files
- `AnjaliKumari_Task3.ipynb` – Jupyter Notebook containing the data cleaning code.
- `retail_sales_cleaned.csv` – Cleaned and processed dataset.
- `Task_3_Data_Cleaning_Summary_Report.pdf` – Data cleaning summary report.

## Conclusion
The dataset was cleaned, standardized, and validated to improve its quality and reliability for further exploratory data analysis and visualization.

Potentially problematic records were flagged for review rather than automatically deleted or imputed, helping preserve the original data for further investigation.

---

**Internship:** Oasis Infobyte (OIBSIP)  
**Track:** Data Analytics  
**Project:** Retail Sales Data Cleaning
