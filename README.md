# 📊 Retail Sales Performance Analysis using Microsoft Excel & Power BI

## Project Overview

This project presents an end-to-end retail sales analysis using the Sample Superstore dataset. The objective was to evaluate sales performance, identify revenue trends, measure regional contributions, and communicate business insights through an interactive Power BI dashboard.

Microsoft Excel was used for data validation, KPI calculations, Pivot Table analysis, and exploratory data analysis, while Microsoft Power BI was used to create an interactive dashboard for business reporting.

---

## Dashboard Preview

![Dashboard](Images/dashboard.png)

*Interactive Power BI dashboard displaying key retail sales metrics and trends.*

---

## Business Objectives

This analysis was conducted to answer the following business questions:

- What is the company's total sales revenue?
- What is the average transaction value?
- Which region generates the highest revenue?
- Which state and city contribute the most sales?
- Which customer generates the highest revenue?
- Which product and product category perform best?
- Which month records the highest sales?
- How is revenue distributed across regions?

---

## Tools Used

- Microsoft Excel
- Microsoft Power BI
- Microsoft Word


---

## Dataset

This project uses the **Sample Superstore** retail dataset, a widely used dataset for practicing business intelligence and data analysis.

The dataset contains transactional retail sales data, including:
-Row ID	
-Order ID	
-Order Date	
-Ship Date	
-Ship Mode	
-Customer ID	
-Customer Name	
-Segment	
-Country	
-City	
-State	
-Postal Code	
-Region	
-Product ID	
-Category	
-Sub-Category	
-Product Name	
-Sales	
-Quantity	
-Discount	
-Profit

**Source:** Kaggle – Sample Superstore Dataset

https://www.kaggle.com/datasets/vivek468/superstore-dataset-final



---

## Data Validation & Preparation

Before conducting the analysis, the dataset was audited to ensure data quality.

Validation steps included:

- Checking for duplicate records using Excel's Remove Duplicates feature.
- Confirming that no fully duplicated rows existed.
- Checking for missing values using Go To Special → Blanks.
- Confirming that no missing values were present.
- Applying Conditional Formatting to:
  - Highlight the Top 10% highest sales values.
  - Highlight sales below the average value.
  - Inspect repeated Order IDs.
- Verifying that repeated Order IDs represented valid multi-item orders rather than duplicate transactions.
- Standardizing currency and date formatting.

---

## Dashboard Features

The Power BI dashboard contains:

- KPI Cards for Total Sales and Average Sales
- Revenue by Category
- Revenue by Region
- Monthly Sales Trend Analysis

---

## Key Findings

| Metric                   | Result                                |
|--------------------------|---------------------------------------|
| Total Transactions       | 9,949                                 |
| Total Sales              | $2,297,201                            |
| Average Sales            | $229.86                               |
| Highest Revenue Region   | West                                  |
| Highest Revenue State    | California                            |
| Highest Revenue City     | New York                              |
| Highest Revenue Category | Technology                            |
| Highest Revenue Product  | Canon imageCLASS 2200 Advanced Copier |
| Largest Customer         | Sean Miller (SM-20320)                |
| Highest Sales Month      | November                              |
--------------------------------------------------------------------

## Regional Sales Performance

| Region  | Total Sales ($) | Market Share |
|---------|-----------------|--------------|
| West    | 725,457.82      | 31.58%       |
| East    | 678,781.24      | 29.55%       |
| Central | 501,239.89      | 21.82%       |
| South   | 391,721.91      | 17.05%       |
--------------------------------------------

## Business Insights

- The West region generated the highest revenue, accounting for 31.58% of total sales.
- California was the highest-performing state by revenue.
- New York generated the highest city-level sales.
- Technology was the highest-performing product category.
- Canon imageCLASS 2200 Advanced Copier generated the highest product revenue.
- November recorded the highest monthly sales volume.

---

## Strategic Recommendations

- Increase marketing efforts in high-performing regions, particularly the West.
- Continue investing in Technology products due to strong sales performance.
- Prepare inventory and staffing for peak sales periods such as November.
- Maintain data validation practices to preserve data quality.

---

## Repository Structure

```text
sales-performance-analysis
│
├── Data
│   └── Sample_Superstore.csv
│
├── Excel
│   └── Sales_Analysis.xlsx
│
├── PowerBI
│   └── Sales_Dashboard.pbix
│
├── Report
│   └── Sales_Analysis_Report.pdf
│
├── Images
│   ├── dashboard.png
│   ├── pivot_table.png
│   ├── conditional_formatting.png
│   
│
└── README.md
```

---

## Skills Demonstrated

- Data Validation
- Data Cleaning
- Conditional Formatting
- Pivot Tables
- KPI Analysis
- Business Reporting
- Dashboard Design
- Data Visualization
- Microsoft Excel
- Microsoft Power BI

---

## Author

**Raisa Akter**

B.Sc. in Computer Science & Engineering

Aspiring Data Analyst