# Oasis Infobyte – Data Analytics Internship

## Level 1 – Task 3: Data Cleaning

### Project Overview

This project focuses on identifying and resolving data quality issues in a deliberately messy e-commerce sales dataset. Using Python and Pandas, the raw dataset was inspected, cleaned, standardised and validated to produce a structured, analysis-ready dataset.

The cleaning process involved investigating missing values, duplicate records, inconsistent formatting, invalid numerical entries, incorrect data types and date inconsistencies. Each cleaning decision was documented throughout the Jupyter Notebook.

### Objective

To demonstrate practical data cleaning and preprocessing skills by transforming an inconsistent raw dataset into a clean and reliable dataset while documenting the methods and decisions applied.

## Dataset

**Dataset name:** Messy E-Commerce Sales Data

**Source:** [Kaggle – Messy E-Commerce Sales Data](https://www.kaggle.com/datasets/kandeeldev/messy-e-commerce-sales-data)

The dataset contains e-commerce order information, including customer details, product categories, quantities, prices, payment methods and order statuses.

**Original dataset dimensions:** 103 rows × 11 columns

### Files Included

| File | Description |
|---|---|
| `messy_ecommerce_sales_data.csv` | Original raw dataset downloaded from Kaggle |
| `cleaned_ecommerce_sales_data.csv` | Final cleaned dataset exported after preprocessing |
| `Cleaning Data(4).ipynb` | Jupyter Notebook containing the complete cleaning process, code, outputs and documentation |

## Data Quality Issues Identified

The initial assessment identified the following issues:

- Missing values in Category, Quantity, Price and Total.
- Invalid numerical entries, including `abd`, `four hundred`, `300$` and `4a`.
- Inconsistent category labels and capitalisation.
- Incorrect or inconsistent data types.
- Non-positive values in Price and Quantity.
- Duplicate records.
- An invalid date entry.
- Inconsistent Total values requiring recalculation.

## Data Cleaning and Preprocessing

The following steps were performed using Python and Pandas:

1. **Initial Data Quality Assessment** – Examined dataset dimensions, missing values, duplicate records, data types, invalid numerical entries and potential range anomalies.

2. **Missing Value Treatment** – Recovered missing categories using product-based mapping and handled missing numerical values using median imputation where appropriate.

3. **Category Standardisation** – Standardised inconsistent category labels and capitalisation.

4. **Price Cleaning** – Corrected recoverable text and currency formats, converted invalid entries into missing values and applied median imputation.

5. **Quantity Cleaning** – Converted invalid numerical entries into missing values, applied median imputation and converted quantities into integer format.

6. **Total Recalculation** – Recalculated Total using Price × Quantity to ensure consistency across records.

7. **Duplicate Removal** – Identified and removed duplicate records.

8. **Invalid Numerical Value Handling** – Investigated and removed records containing non-positive Price or Quantity values.

9. **Outlier Detection and Investigation** – Applied the Interquartile Range (IQR) method to identify potential outliers. Investigated unusual Total values and retained them where calculations were valid.

10. **Date Cleaning and Validation** – Converted valid dates into datetime format and removed the record containing an invalid date.

11. **Final Data Validation** – Checked missing values, duplicates, data types, date validity and final dataset dimensions.

## Before and After Cleaning

| Data Quality Metric | Original Dataset | Cleaned Dataset |
|---|---:|---:|
| Total Records | 103 | 96 |
| Columns | 11 | 11 |
| Missing Values | 32 | 0 |
| Duplicate Records | 1 | 0 |
| Invalid Dates | 1 | 0 |

### Final Outcome

- Reduced the dataset from 103 to 96 records.
- Addressed all 32 initially identified missing values.
- Removed duplicate records identified during the cleaning process.
- Standardised category labels and numerical formats.
- Corrected data types, including dates, identifiers and numerical columns.
- Removed records containing non-positive Price or Quantity values.
- Investigated and retained mathematically consistent potential outliers.
- Validated the final dataset to confirm no remaining missing values, duplicate records or invalid dates.

The final dataset contains **96 records and 11 columns** and was exported successfully as a CSV file.

## Technologies and Tools

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Git and GitHub

## Repository Structure

```text
Oasis-Infobyte-Task-3-Data-Cleaning/
│
├── Cleaning Data(4).ipynb
├── messy_ecommerce_sales_data.csv
├── cleaned_ecommerce_sales_data.csv
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Ensure Python and Jupyter Notebook are installed.
3. Install the required libraries:

```bash
pip install pandas numpy jupyter
```

4. Open `Cleaning Data(4).ipynb` in Jupyter Notebook.
5. Ensure the original CSV file, `messy_ecommerce_sales_data.csv`, is in the same directory as the notebook.
6. Run the notebook cells sequentially to reproduce the data cleaning process and export the cleaned dataset.

## Author

**Pranjal Lalit Chavle**

Data Analytics Intern – Oasis Infobyte

[GitHub Profile](https://github.com/PranjalChavle)

---

*This project was completed as part of the Oasis Infobyte Data Analytics Internship – Level 1, Task 3.*
