# Retail Sales Exploratory Data Analysis (EDA)

**Oasis Infobyte – Data Analytics Internship**  
**Track:** Data Analytics  
**Level:** 1  
**Task:** Task 1 – EDA on Retail Sales Data

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a retail sales dataset to identify sales trends, understand customer demographics and examine purchasing behaviour.

Using Python and data visualisation techniques, the analysis explores transaction patterns, product category performance and relationships between numerical variables to derive meaningful business insights.

## Objectives

- Examine the structure and quality of the retail sales dataset.
- Calculate descriptive statistics for numerical variables.
- Analyse monthly and quarterly sales trends.
- Explore customer age and gender distributions.
- Compare product categories based on quantity sold and revenue generated.
- Examine correlations between numerical variables.
- Identify additional patterns through data visualisation.
- Provide actionable business recommendations based on the findings.

## Dataset

**Dataset:** Retail Sales Dataset  
**Source:** [Kaggle – Retail Sales Dataset](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset)

The dataset contains **1,000 records and 9 columns**, including:

- Transaction ID
- Date
- Customer ID
- Gender
- Age
- Product Category
- Quantity
- Price per Unit
- Total Amount

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- KaggleHub
- Jupyter Notebook

## Analysis Performed

### 1. Data Loading and Initial Inspection
Loaded the dataset and examined its dimensions, column names, data types, missing values and duplicate records.

### 2. Data Type Conversion
Converted the Date column into datetime format to support time-based analysis.

### 3. Descriptive Statistical Analysis
Calculated mean, median, mode and standard deviation for numerical variables to understand customer demographics and transaction characteristics.

### 4. Time Series Analysis
Analysed monthly and quarterly sales trends using line charts to identify changes in sales performance over time.

### 5. Customer Demographic Analysis
Explored customer age groups and gender distribution using appropriate visualisations.

### 6. Product Category Analysis
Compared the three available product categories — Clothing, Electronics and Beauty — based on total quantity sold and revenue generated.

### 7. Correlation Analysis
Created a correlation matrix and heatmap to examine relationships between age, quantity, price per unit and total amount.

### 8. Additional Visualisation
Used a box plot to compare transaction amount distributions across product categories and identify potential outliers.

## Key Findings

- The dataset contains 1,000 records with no missing values or exact duplicate rows.
- Female customers account for 51% of transactions, while male customers account for 49%.
- The 46–55 age group represents the largest customer age segment.
- Clothing recorded the highest quantity sold, with 894 units.
- Electronics generated the highest revenue, amounting to 156,905.
- Price per Unit and Total Amount showed a strong positive correlation of 0.85.
- The box plot highlighted variation in transaction amounts and some unusually high-value transactions across product categories.

## Business Recommendations

1. **Seasonal Sales Planning:** Use monthly and quarterly sales trends to improve inventory planning and prepare for periods of higher demand.
2. **Customer-Focused Marketing:** Use customer demographic insights to develop targeted marketing campaigns.
3. **Product Category Strategy:** Review the performance of Clothing and Electronics to identify opportunities for increasing sales volume and revenue.
4. **Transaction Monitoring:** Investigate unusually high-value transactions to better understand purchasing patterns and revenue contributions.

## Project Limitations

- The dataset contains only three product categories.
- Individual product names are not available, so identifying the top 10 best-selling individual products is not possible.
- The dataset covers a limited period and may not represent long-term retail sales trends.
- Additional information, such as customer preferences and marketing activities, is not available for further analysis.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn kagglehub jupyter
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open `EDA on Retail Sales Data.ipynb`.
5. Run the notebook cells sequentially. The dataset is downloaded through KaggleHub in the notebook.

## Project Structure

```text
OIBSIP/
│
└── Data-Analytics-L1-Task1-EDA-on-Retail-Sales-Data/
    │
    ├── EDA on Retail Sales Data.ipynb
    ├── README.md
    └── screenshots/
        └── [Project output screenshots]
```

## Conclusion

This project demonstrates the use of exploratory data analysis to understand retail sales performance, customer demographics and purchasing behaviour. The findings provide useful insights into sales trends and product category contributions, supporting data-driven business decisions.

---

**Intern:** Pranjal Lalit Chavle  
**Organisation:** Oasis Infobyte  
**Domain:** Data Analytics
