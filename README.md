
# Olist E-Commerce Performance Analysis | Power BI & Excel

## 1. Project Overview


This project presents an analysis of the Brazilian Olist e-commerce dataset using Microsoft Power BI and Excel.

The goal is to analyze business performance, delivery efficiency, and customer satisfaction using data preparation, KPI calculations, and interactive dashboards.

## 2. Business Questions

- How do monthly payments and order volumes evolve over time?
- Which product categories generate the highest sales?
- How efficiently are customer orders delivered?
- How are delivery delays associated with customer satisfaction?
- Which regions experience the highest late delivery rates?

## 3. Tools and Technologies

- Microsoft Power BI Desktop
- Power Query (Data Import and Preparation)
- DAX (Measures and Calculated Columns)
- Data Modeling and Table Relationships
- Exploratory Data Analysis (EDA)
- Data Quality Validation
- Interactive Dashboards and Data Visualization

## 4. Dataset

The project uses the Brazilian E-Commerce Public Dataset by Olist, containing approximately 100,000 orders placed between 2016 and 2018.

The dataset includes information about customers, orders, products, payments, and customer reviews.

**Source:** [Olist Brazilian E-Commerce Dataset - Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

**Dataset License:** CC BY-NC-SA 4.0

## 5. Methodology

1. Importing CSV files into Power BI.
2. Preparing data using Power Query.
3. Creating relationships between tables.
4. Creating DAX measures and calculated columns.
5. Calculating key performance indicators (KPIs).
6. Creating two interactive dashboards with state and month filters.
7. Checking the data for unusual values and possible quality issues.
8. Analyzing the results and suggesting possible improvements.


## 6. Dashboard 1: Executive Overview

![Executive Overview](Executive_Overview.png)

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Payments | R$16.01M |
| Total Orders | 99,441 |
| Average Order Value | R$160.99 |
| Average Review Score | 4.09/5 |


This dashboard provides an overview of business performance through:

- Monthly payment trends
- Order status distribution
- Top 10 product categories by total item sales value
- Interactive filtering by customer state and month

## 7. Dashboard 2: Customer & Delivery Analysis

![Customer and Delivery Analysis](Customer_Delivery_Analysis.png)

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Average Delivery Time | 12.50 days |
| On-Time Delivery Rate | 93.23% |
| Late Delivery Rate | 6.77% |
| Average Review Score | 4.09/5 |

This dashboard evaluates delivery efficiency and customer satisfaction through:

- On-time versus late delivery distribution
- Average customer review scores by delivery status
- Late delivery rates across Brazilian states
- Interactive filtering by customer state and month

Delivery performance rates are calculated using delivered orders with valid actual and estimated delivery dates.

## 8. Key Business Insights

### Business Performance

- Monthly payments show an overall upward trend through August 2018.
- Health & Beauty is the leading product category by total item sales value, followed by Watches & Gifts and Bed, Bath & Table.
- Approximately 97% of orders were successfully delivered.
- The average payment value per order is R$160.99.

### Delivery Performance and Customer Satisfaction

- Ontime deliveries receive an average review score of approximately 4.3/5, compared with 2.3/5 for late deliveries.
- Late deliveries are associated with substantially lower customer satisfaction.
- Delivery performance varies across Brazilian states.
- Alagoas, Maranhão, Sergipe, and Piauí exhibit considerably higher late delivery rates than the overall rate of 6.77%.

## 9. Data Quality Assessment

An unusually sharp decline in monthly payments was observed at the end of 2018.

To investigate this anomaly, monthly order volumes and payment values were examined.

| Month | Total Orders | Total Payments |
|---|---:|---:|
| May 2018 | 6,873 | R$1,153,982 |
| June 2018 | 6,167 | R$1,023,881 |
| July 2018 | 6,292 | R$1,066,541 |
| August 2018 | 6,512 | R$1,022,425 |
| September 2018 | 16 | R$4,440 |
| October 2018 | 4 | R$590 |

The number of orders decreased by approximately 99.75% between August and September 2018.

This suggests potentially incomplete data coverage rather than an actual collapse in business activity.

To avoid misleading conclusions, September and October 2018 were excluded from the monthly payment trend visualization using a visual-level filter.

All records were retained in the overall KPIs and other dashboard visualizations.



## 10. Business Recommendations

Based on my analysis, I would recommend the following:

- Reduce delivery delays to improve customer satisfaction.
- Investigate why some states have higher late delivery rates.
- Monitor delivery performance and customer review scores regularly.
- Check data completeness before comparing monthly results.

## 11. Limitations

- The data for September and October 2018 may be incomplete.
- Customer satisfaction may also depend on factors other than delivery time.
- Further analysis is needed to understand the reasons for delivery delays.
- Total payments do not represent the company's profit or net revenue.

## 12. Repository Contents

| File | Description |
|---|---|
| Olist_Ecommerce_Analysis.pbit | Power BI report template |
| Executive_Overview.png | Executive dashboard screenshot |
| Customer_Delivery_Analysis.png | Customer and delivery dashboard screenshot |
| Olist_Ecommerce_Excel_Analysis.xlsx | Excel analysis workbook |
| Excel_Dashboard.png | Excel dashboard screenshot |
| README.md | Project documentation |

## 13. How to Use the Power BI Template

1. Download the original dataset from the Kaggle link provided above.
2. Extract the CSV files into a local folder.
3. Download `Olist_Ecommerce_Analysis.pbit` from this repository.
4. Open the template using Microsoft Power BI Desktop.
5. Update the data source paths in Power Query to match the local CSV files.
6. Apply the changes and refresh the data.

The Power BI template contains the report design, data model, relationships, and DAX calculations without the imported dataset.


## 14. Skills Demonstrated

- Data import and preparation using Power Query
- Creating relationships between tables
- Creating DAX measures and calculated columns
- Calculating and displaying KPIs
- Creating charts and interactive dashboards
- Using slicers and filters
- Basic exploratory data analysis
- Identifying potential data quality issues
- Interpreting dashboard results


## 15. Excel Data Analysis

The same e-commerce dataset was analyzed using Microsoft Excel to practice data preparation, analysis, and dashboard creation.

### Excel Dashboard

![Excel Dashboard](Excel_Dashboard.png)

### Excel Skills Demonstrated

- Power Query: importing, cleaning, and transforming CSV data.
- XLOOKUP (XVERWEIS): combining customer and order information.
- PivotTables (Pivot-Tabellen) and PivotCharts: analyzing orders by region.
- Slicers (Datenschnitte) and conditional formatting.
- Excel functions: IF, OR, COUNTIF, COUNTIFS, SUMIF, SUMIFS, and AVERAGE.
- KPI calculation and dashboard creation.

### Key Findings

| KPI | Value |
|---|---:|
| Total Orders | 99,441 |
| Total Payments | R$16.01M |
| Average Delivery Time | 12.50 days |
| Overall Late Delivery Rate | 6.77% |
| Late Delivery Rate in Maranhão | 17.43% |

## 16. Data License

The dataset is provided by Olist on Kaggle under the
[CC BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/).

I used this dataset to practice data analysis with Power BI and Excel.

The dataset and its adapted versions are shared under the same license for non-commercial use.

## Author

Sona Parehkar