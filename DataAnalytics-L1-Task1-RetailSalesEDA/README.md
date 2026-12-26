# Retail Sales Exploratory Data Analysis (EDA)

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a retail sales dataset containing 1,000 transactions and 9 columns. The objective is to analyze retail sales performance, identify customer purchasing patterns, explore category-wise revenue, and understand sales trends over time.

Using Python and data visualization libraries, the project transforms raw transaction data into meaningful insights that can support data-driven business decisions.

## Objectives

- Understand the structure and characteristics of the retail sales dataset.
- Perform data inspection and identify missing values.
- Calculate descriptive statistics for numerical variables.
- Analyze monthly and quarterly sales trends.
- Explore customer purchasing patterns based on age and gender.
- Evaluate revenue contributions across product categories.
- Identify potential outliers and examine relationships between numerical variables.
- Provide meaningful business recommendations based on the findings.

## Dataset Description

The dataset contains **1,000 records and 9 columns**.

| Column | Description |
|---|---|
| Transaction ID | Unique transaction identifier |
| Date | Date of transaction |
| Customer ID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Category of purchased product |
| Quantity | Number of units purchased |
| Price per Unit | Price of each unit |
| Total Amount | Total transaction amount |

**Dataset Information:**
- Total Records: 1,000
- Total Columns: 9
- Missing Values: 0
- Data Period: January 2023 – January 2024

## Tools & Technologies

- **Python** – Data analysis and processing
- **Jupyter Notebook** – Development environment
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization

## Analysis Performed

### 1. Data Inspection
- Loaded the dataset using Pandas.
- Examined dataset dimensions, column names, and data types.
- Reviewed the first few records.

### 2. Data Quality Analysis
- Checked missing values across all columns.
- Inspected numerical and categorical variables.
- Converted the Date column into datetime format.

### 3. Descriptive Statistical Analysis
- Calculated Mean, Median, Mode, and Standard Deviation.
- Used descriptive statistics to understand transaction patterns.

### 4. Sales Trend Analysis
- Analyzed monthly sales performance.
- Compared quarterly revenue.
- Identified periods with higher and lower sales.

### 5. Customer Analysis
- Examined transaction distribution by age groups.
- Compared purchasing patterns across gender categories.

### 6. Product Category Analysis
- Analyzed revenue contributions across product categories.
- Compared transaction amount distributions.
- Identified potential high-value outliers using boxplots.

### 7. Correlation Analysis
- Examined relationships between numerical variables.
- Used correlation analysis to understand associations between transaction amount, quantity, price, and age.

## Key Findings

1. **Monthly Sales:** May 2023 recorded the highest monthly sales of ₹53,150.

2. **Quarterly Sales:** Q4 2023 recorded the highest quarterly sales of ₹1,26,190.

3. **Age Group Analysis:** The 46–55 age group recorded the highest number of transactions.

4. **Gender Analysis:** Female customers accounted for 51% of transactions, while male customers accounted for 49%.

5. **Category Performance:** Electronics generated the highest category revenue of ₹1,56,905.

6. **Correlation Analysis:** Price per Unit showed a strong positive correlation with Total Amount (0.85).

7. **Outlier Analysis:** Potential high-value outliers were observed in the Clothing category, particularly around ₹1,500 and ₹2,000.

## Business Recommendations

- **Sales Planning:** Investigate the factors contributing to higher sales during May and Q4.
- **Category Strategy:** Review Electronics and Clothing performance and maintain appropriate inventory levels.
- **Customer Segmentation:** Use age-group purchasing patterns to develop targeted marketing strategies.
- **Transaction Monitoring:** Investigate unusual high-value transactions to identify genuine purchases or possible data quality issues.
- **Sales Monitoring:** Track monthly sales regularly to identify changes in sales performance.

## Dataset Limitation

The dataset contains product category information but does not include individual product names. Therefore, identifying the Top 10 best-selling individual products was not possible.

## Project Folder Structure

```text
DataAnalytics-L1-EDARetailSales/
│
├── notebooks/
│   └── Task_1_on_retail_Sales_EDA.ipynb
│
├── data/
│   └── raw/
│       └── retail_sales_eda.csv
│
├── assets/
│   └── charts/
│
├── outputs/
│   ├── retail_sales_eda_summary.csv
│   ├── retail_sales_eda_report.pdf
│   └── retail_sales_eda_summary.txt
│
├── docs/
│   └── retail_sales_eda_documentation.docx
│
└── README.md
```

## Conclusion

The exploratory data analysis provided useful insights into retail sales performance, customer transaction patterns, and product category contributions.

The analysis highlighted important sales trends, identified potential outliers, and examined relationships between numerical variables. These findings can help support better sales planning, customer segmentation, inventory management, and business decision-making.

## Author

**Anjali Kumari**

- **Internship Organization:** Oasis Infobyte
- **Track:** Data Analytics
- **Level:** Level 1
- **Project:** Retail Sales Exploratory Data Analysis (EDA)
- **Technologies:** Python, Pandas, NumPy, Matplotlib, Seaborn

---

*This project was completed as part of the Oasis Infobyte Data Analytics Internship Program.*
