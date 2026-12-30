# Customer Segmentation Analysis – Oasis Infobyte Internship (Level 1, Task 2)

## Project Overview

This project focuses on customer segmentation using transactional data to identify different customer behaviour patterns and support data-driven marketing strategies.

The analysis applies **RFM (Recency, Frequency and Monetary) analysis** and **K-Means clustering** to group customers according to their purchasing behaviour. To account for different currencies, clustering was performed separately across seven currency groups.

## Objectives

- Analyse customer purchasing behaviour using transactional data.
- Calculate Recency, Purchase Frequency and Monetary Value (RFM).
- Apply feature scaling to prepare data for clustering.
- Use the Elbow Method to determine the appropriate number of clusters.
- Apply K-Means clustering to identify distinct customer groups.
- Interpret customer segments and suggest targeted marketing strategies.

## Tools and Technologies

- **Python**
- **Jupyter Notebook**
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **Scikit-learn** – Feature scaling and K-Means clustering

## Project Workflow

1. **Data Loading and Exploration:** Loaded the customer master and transaction datasets and examined their structure and quality.
2. **Data Cleaning and Preparation:** Validated records, handled missing values where appropriate, converted date fields and filtered completed transactions.
3. **Exploratory Data Analysis:** Examined purchasing patterns and calculated descriptive statistics.
4. **RFM Analysis:** Created customer-level Recency, Purchase Frequency and Monetary Value features.
5. **Feature Scaling:** Applied StandardScaler separately to each currency group.
6. **K-Means Clustering:** Used the Elbow Method and applied K-Means with three clusters to each currency group.
7. **Customer Profiling:** Analysed cluster characteristics and assigned meaningful customer segment labels.
8. **Visualisation and Recommendations:** Compared customer distributions and developed marketing recommendations for the identified segments.

## Customer Segments Identified

| Customer Segment | Description |
|---|---|
| High-Value, Frequent | Customers with frequent purchases, higher monetary value and relatively recent activity. |
| Moderate-Value, Regular | Customers demonstrating regular purchasing behaviour and moderate monetary contribution. |
| At-Risk, Low-Engagement | Customers with longer periods since their last purchase and lower purchasing activity. |

## Key Findings

- Analysed customer purchasing behaviour using Recency, Purchase Frequency and Monetary Value.
- Identified three customer clusters within each of the seven currency groups: USD, GBP, EUR, CAD, AUD, INR and AED.
- Classified customers into three overall business segments based on their cluster profiles.
- Identified opportunities for targeted retention, engagement and loyalty campaigns.

## Business Recommendations

- **High-Value, Frequent:** Introduce loyalty rewards, exclusive offers and personalised experiences to retain valuable customers.
- **Moderate-Value, Regular:** Encourage repeat purchases through targeted promotions, product recommendations and cross-selling.
- **At-Risk, Low-Engagement:** Develop re-engagement campaigns, personalised discounts and follow-up communications to encourage customers to return.
## Repository Contents

This repository contains the Jupyter Notebook and supporting CSV files generated during the customer segmentation analysis.

| File | Description |
|---|---|
| `PranjalChavle_Task2_Customer_Segmentation_Analysis.ipynb` | Complete Jupyter Notebook containing data exploration, data preparation, RFM analysis, feature scaling, K-Means clustering, customer profiling, visualisations and business recommendations. |
| `Combined_Cluster_Results.csv` | Exported results combining the K-Means cluster profiles from all seven currency groups (USD, GBP, EUR, CAD, AUD, INR and AED). Includes cluster-level RFM metrics and customer counts. |
| `Customer_Segment_Summary.csv` | Final customer segmentation summary showing the number and percentage of customers in each of the three identified business segments. |
| `README.md` | Project documentation outlining the objectives, methodology, tools, findings and business recommendations. |

### Supporting CSV Files

The two CSV files are provided as separate outputs to make the clustering results and final customer segmentation summaries accessible without running the entire notebook again.

- **Combined Cluster Results:** Provides the detailed cluster-level results for each currency group.
- **Customer Segment Summary:** Provides an overall overview of the three customer segments identified through the analysis.


## Conclusion

This project demonstrates how RFM analysis and K-Means clustering can be used to understand customer purchasing behaviour and identify meaningful customer segments. The findings provide a foundation for targeted marketing strategies, improved customer engagement and data-driven business decisions.

---

**Internship:** Oasis Infobyte – Data Analytics Internship  
**Level:** 1  
**Task:** 2 – Customer Segmentation Analysis  

**Author:** Pranjal Chavle
