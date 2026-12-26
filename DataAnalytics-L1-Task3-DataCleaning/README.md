# Retail Data Cleaning and Preprocessing

## Project Overview

This project focuses on cleaning and preprocessing a retail orders dataset using Python. The notebook investigates data quality issues, removes exact duplicate records, standardizes inconsistent categorical values, converts mixed-format fields into suitable data types, and flags records that require further review.

The objective is to prepare a more consistent dataset for reliable analysis while preserving potentially meaningful records, such as negative quantities that may represent returns.

## Project Objectives

- Inspect the dataset structure, columns, data types, and descriptive statistics.
- Identify missing values and measure their distribution.
- Detect and remove exact duplicate rows.
- Investigate repeated order identifiers and customer identifiers.
- Identify missing, zero, and negative quantity values.
- Convert `UnitPrice` from mixed text/numeric values into a numeric column.
- Detect potential price outliers using the Interquartile Range (IQR) method.
- Standardize inconsistent product category and city labels.
- Convert mixed-format order dates into a datetime format.
- Add issue flags and export the cleaned dataset.

## Dataset Description

The notebook expects the source file to be named `raw_sales_data.csv`.

The dataset contains the following fields:

| Column | Description |
|---|---|
| `OrderID` | Order identifier |
| `CustomerID` | Customer identifier |
| `City` | City recorded for the order |
| `Category` | Product category |
| `Quantity` | Quantity recorded for the order |
| `UnitPrice` | Unit price, initially containing mixed numeric/text values |
| `OrderDate` | Order date, initially containing mixed date formats |
| `PaymentMode` | Payment method |

The notebook reports 3,060 rows before duplicate removal and 3,000 rows after removing 60 exact duplicate rows.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy

## Data Cleaning Process

### 1. Initial Data Inspection
- Loaded the source CSV using Pandas.
- Reviewed dataset dimensions, sample records, data types, and descriptive statistics.
- Checked missing-value counts and percentages.

### 2. Duplicate Record Handling
- Checked exact duplicate rows.
- Investigated repeated `OrderID` values.
- Removed exact duplicate records using `drop_duplicates()`.
- The notebook reports 60 exact duplicate rows removed, leaving 3,000 rows.
- Repeated `CustomerID` values were inspected; customer identifiers were not treated as unique transaction keys.

### 3. Missing and Invalid Quantity Checks
- Identified missing quantity values.
- Flagged negative quantities as `Negative - Possible Return`.
- Flagged zero quantities as `Zero - Needs Review`.
- Kept valid quantities as `Valid`.

### 4. Unit Price Standardization
- Removed the `Rs.` text prefix and whitespace from `UnitPrice`.
- Converted `-` placeholders and unparseable values to missing values.
- Converted the column to a numeric data type.

### 5. Outlier Detection
- Applied the IQR method to `UnitPrice`.
- Used the lower and upper IQR limits to identify potential outliers.
- Added a `UnitPrice_Outlier` flag with `Normal`, `Missing`, and `Outlier` categories.
- The notebook identifies 36 potential outliers (1.2% of the 3,000 rows).

### 6. Category Standardization
- Corrected inconsistent spellings and capitalization in product categories.
- Standardized category labels to Clothing, Electronics, Furniture, Groceries, and Stationery.

### 7. City Standardization
- Removed leading/trailing spaces.
- Standardized capitalization.
- Mapped `Bengaluru` to `Bangalore`.
- Retained `New Delhi` as a separate value.

### 8. Date and Missing Categorical Values
- Converted mixed-format `OrderDate` values to datetime using Pandas.
- Filled missing values in `City`, `Category`, and `PaymentMode` with `Unknown`.
- Missing `Quantity` and `UnitPrice` values were retained and flagged rather than imputed.

## Key Findings

| Check | Result |
|---|---:|
| Rows before duplicate removal | 3,060 |
| Exact duplicate rows removed | 60 |
| Rows after duplicate removal | 3,000 |
| Exact duplicate rows remaining | 0 |
| Missing quantity values | 90 |
| Negative quantity values | 63 |
| Zero quantity values | 27 |
| Potential UnitPrice outliers | 36 (1.2%) |
| Missing UnitPrice values | 90 |
| Missing City values filled as `Unknown` | 90 |
| Missing Category values filled as `Unknown` | 90 |
| Missing PaymentMode values filled as `Unknown` | 90 |

### Quantity Issue Classification

- Valid: 2,820 records
- Missing: 90 records
- Negative – Possible Return: 63 records
- Zero – Needs Review: 27 records

### Unit Price Classification

- Normal: 2,874 records
- Missing: 90 records
- Outlier: 36 records

## Output

The notebook exports the processed dataset as:

`retail_sales_cleaned.csv`

The exported dataset includes the original order fields along with two additional quality flags:

- `Quantity_Issue`
- `UnitPrice_Outlier`

## Important Notes and Limitations

- Negative quantities may represent returns or corrections; they should not be deleted without business confirmation.
- Zero quantities require review because they may represent incomplete or invalid transactions.
- Potential outliers are flagged, not automatically removed.
- Missing `Quantity` and `UnitPrice` values remain missing in the exported data. No numeric imputation is performed in this notebook.
- Missing categorical values are represented as `Unknown`.
- The notebook uses `dayfirst=True` while parsing mixed date formats. Date interpretations should be validated against the source system if exact date meaning is business-critical.
- `OrderID` is investigated for repetition, but the notebook does not automatically remove non-identical rows that share an order identifier.

## How to Run the Notebook

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy jupyter
   ```

3. Place the source dataset at `data/raw/raw_sales_data.csv`.
4. Open the notebook from the `notebooks/` directory.
5. Update the input and output paths as shown below, then run the cells in order.

   ```python
   df = pd.read_csv("../data/raw/raw_sales_data.csv")
   ```

   ```python
   df.to_csv("../data/processed/retail_sales_cleaned.csv", index=False)
   ```

## Project Folder Structure

```text
DataAnalytics-L1-Task3-DataCleaning/
│
├── notebooks/
│   └── AnjaliKumari_Task3.ipynb
│
├── data/
│   ├── raw/
│   │   └── raw_sales_data.csv
│   └── processed/
│       └── retail_sales_cleaned.csv
│
├── outputs/
│   └── data_cleaning_summary.txt
│
├── docs/
│   └── data_cleaning_documentation.docx
│
└── README.md
```

## Conclusion

The project improves the consistency of the retail orders dataset by removing exact duplicate records, standardizing category and city values, converting price and date fields, and identifying records that require additional attention. The cleaned output retains important data-quality flags so that downstream analysis can distinguish valid records from missing, unusual, or potentially problematic values.

## Author

**Anjali Kumari**

- **Organization:** Oasis Infobyte
- **Track:** Data Analytics
- **Level:** Level 1
- **Task:** Task 3 – Data Cleaning
- **Tools:** Python, Pandas, NumPy, Jupyter Notebook

---

*This project was completed as part of the Oasis Infobyte Data Analytics Internship Program.*

