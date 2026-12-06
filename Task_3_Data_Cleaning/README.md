# Retail Sales Data Cleaning

## Project Overview
This project focuses on cleaning and preparing a Retail Sales dataset using Python and Pandas as part of the Oasis Infobyte Internship (OIBSIP).

## Dataset Information
- Original Records: 3,060
- Final Records: 3,000
- Original Columns: 8
- Final Columns: 10

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Data Cleaning Steps
1. Dataset inspection and exploration
2. Duplicate record removal
3. Missing value analysis and handling
4. Quantity validation and issue classification
5. UnitPrice conversion and outlier detection using IQR
6. Category standardization
7. City standardization
8. Payment mode validation
9. Date format conversion
10. Final data validation

## Final Results
- 60 duplicate rows removed
- 0 duplicate rows remaining
- 90 missing Quantity values retained
- 90 missing UnitPrice values retained
- Categorical missing values labelled as Unknown
- 36 UnitPrice outliers flagged for review

## Project Files
- `AnjaliKumari_Task3.ipynb` – Data cleaning code
- `retail_sales_cleaned.csv` – Cleaned dataset
- `Task_3_Data_Cleaning_Summery_Report.pdf` – Data cleaning report

## Conclusion
The dataset was cleaned, standardized, and validated for further exploratory data analysis and visualization. Potentially problematic records were flagged rather than automatically deleted or imputed.
