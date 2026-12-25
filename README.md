# Pakistan E-Commerce Sales Analysis

## 1. Project Overview

The **Pakistan E-Commerce Sales Analysis** project explores e-commerce transaction data to understand sales performance, order trends, product category performance, discount patterns, and customer order behavior.

The project uses Microsoft Excel for data cleaning and exploratory analysis and Microsoft Power BI to develop an interactive sales dashboard.

The main objective is to transform raw e-commerce data into meaningful insights that can help understand business performance and sales patterns.

## 2. Dataset Information

**Dataset Name:** Pakistan's Largest E-Commerce Dataset  
**Source:** [Kaggle – Pakistan's Largest E-Commerce Dataset](https://www.kaggle.com/datasets/zusmani/pakistans-largest-ecommerce-dataset)  
**Data Period:** March 2016 – August 2018  
**Cleaned Records:** Approximately 584,524 rows

The dataset contains e-commerce transaction information, including order IDs, product categories, prices, quantities, discounts, payment methods, order dates, and order statuses.

*Note: The original raw dataset is not included in this repository.*

## 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and exploratory analysis |
| Power Query | Data transformation and preparation |
| Excel PivotTables | Analysis of business questions |
| Excel Charts | Visual representation of analysis |
| Microsoft Power BI | Interactive dashboard development |
| GitHub | Project documentation and version control |

## 4. Data Cleaning and Preparation

The dataset was cleaned and prepared using Excel Power Query.

The cleaning process included:

- Removing empty rows and invalid records.
- Handling missing and null values.
- Correcting data type errors.
- Investigating malformed and inconsistent records.
- Creating a Discount Rate calculated column.
- Grouping transactions into Discount Groups.
- Creating Price Segments for comparative analysis.

After cleaning, approximately 584,524 records remained for analysis.

## 5. Business Questions and Excel Analysis

Five business questions were explored using Excel PivotTables and charts.

### Question 1: Seasonal Trends

**Business Question:** How do order volume and revenue change month by month, and are there seasonal spikes?

Analysis:
- Monthly Order Trends
- Monthly Revenue Trends

### Question 2: Category Performance

**Business Question:** Which product categories generate the most revenue, and which have the highest cancellation rates?

Analysis:
- Revenue by Product Category
- Cancellation Rate by Product Category

### Question 3: Discount Effect

**Business Question:** Does a higher discount lead to more orders, and which categories are more responsive to discounts?

Analysis:
- Orders by Discount Level
- Average Discount Rate by Product Category

### Question 4: Order Status Breakdown

**Business Question:** What percentage of orders are completed, canceled, refunded, or in other statuses?

Analysis:
- Order Status Distribution
- Order Status Distribution by Product Category

### Question 5: Price Segment Analysis

**Business Question:** Do cheaper products sell more, or do expensive products generate more revenue?

Analysis:
- Orders by Price Segment
- Revenue by Price Segment

## 6. Power BI Interactive Dashboard

An interactive dashboard was developed in Microsoft Power BI to present the key sales performance indicators and analysis findings.

### Key Performance Indicators (KPIs)

The dashboard displays four main KPIs:

- **Total Revenue:** Overall revenue generated.
- **Total Orders:** Total distinct orders.
- **Total Quantity Sold:** Total quantity of products sold.
- **Cancellation Rate:** Percentage of canceled orders.

### Interactive Filters

The dashboard includes dropdown filters for:

- Product Category
- Year
- Order Status
- Month

These filters allow users to explore the data according to different selection criteria.

### Dashboard Visualizations

The dashboard contains the following visualizations:

1. Orders by Discount Group
2. Revenue by Discount Group
3. Total Revenue and Total Orders by Month and Year
4. Revenue by Category
5. Order Status Percentage
6. Revenue by Price Segment

### Dashboard Preview

**Insert your Power BI dashboard screenshot below.**

Save the screenshot in the repository's `images` folder using this filename:

`dashboard.png`

Then insert it here:

![Pakistan E-Commerce Sales Dashboard](images/dashboard.png)

## 7. Project Workflow

The project followed these steps:

1. Collected the e-commerce dataset from Kaggle.
2. Cleaned and transformed the data using Excel Power Query.
3. Explored the dataset and answered five business questions using Excel PivotTables and charts.
4. Used the prepared data to develop an interactive Power BI dashboard.
5. Presented the sales analysis through KPIs, visualizations, and interactive filters.

## 8. Repository Structure

The repository is organized as follows:

```text
Pakistan_Ecommerce_Sales_Analysis/
│
├── Excel_Analysis/
│   └── [Your_Excel_Workbook.xlsx]
│
├── PowerBI_Dashboard/
│   └── [Your_Dashboard.pbix]
│
├── images/
│   └── dashboard.png
│
└── README.md
```

*Replace the placeholder filenames with the actual filenames in your repository.*

## 9. Project Files

- **Excel Workbook:** Contains the cleaned data workflow, PivotTables, and analysis charts.
- **Power BI File:** Contains the interactive sales dashboard.
- **Dashboard Screenshot:** Provides a preview of the final dashboard.

## 10. Author

**Parvana Akbari**

GitHub: [Your GitHub Profile](https://github.com/ParvanaAkbari1382)

---

*This project was developed as a practical data analytics project to apply data cleaning, exploratory analysis, and business intelligence visualization skills.*