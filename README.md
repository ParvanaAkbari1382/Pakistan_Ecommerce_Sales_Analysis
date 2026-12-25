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

## 5. Excel Analysis: Business Questions and Findings

Excel and Power Query were used to clean, transform, and analyze the dataset. PivotTables and charts were created to investigate five business questions.

### 5.1 Seasonal Trends

**Business Question:** How do order volume and revenue change month by month, and are there seasonal spikes?

**Analysis Performed:**
- Monthly Order Trends
- Monthly Revenue Trends

**Visual Evidence:**


![Monthly Order Trends](images/seasonal_trend1.png)



![Monthly Revenue Trends](images/seasonal_trend2.png)

**Key Findings:**
- Monthly Order Trends: Order volume shows a strong seasonal pattern, with November consistently recording the highest activity. Orders peaked at approximately 56,000 in November 2016 and 58,000 in November 2017. Additional increases were observed in March 2018 (~35,000) and May 2017–2018 (~20,000), indicating recurring periods of higher customer demand.

- Monthly Revenue Trends: Revenue demonstrates significant growth, with November 2017 recording the highest monthly revenue of Rs. 799,579K, nearly three times the November 2016 figure of Rs. 268,305K. Revenue also remained relatively strong in 2018, reaching Rs. 420,142K in March and Rs. 459,224K in May, suggesting sustained revenue performance beyond the November peak.

Why this is better: It uses analytical language such as seasonal pattern, order volume, customer demand, revenue growth, and sustained performance while keeping the findings objective and supported by your data.

### 5.2 Category Performance

**Business Question:** Which product categories generate the most revenue, and which have the highest cancellation rates?

**Analysis Performed:**
- Revenue by Product Category
- Cancellation Rate by Product Category

**Visual Evidence:**

![Revenue by Product Category](images/category_performance1.png)

![Cancellation Rate by Product Category](images/category_performance2.png)

**Key Findings:**
- Revenue by Product Category: Mobiles & Tablets is the leading revenue-generating category, contributing approximately Rs. 2,500,000K in total sales. Appliances (~Rs. 650,000K) and Entertainment (~Rs. 530,000K) rank second and third, respectively. In contrast, School & Education and Books contribute minimal revenue, highlighting a significant difference in sales performance across product categories.

- Cancellation Rate by Product Category: The Others category records the highest cancellation rate at approximately 64%, followed by Entertainment (~48%), Mobiles & Tablets (~47%), Computing (~43%), and Appliances (~41%). Books (~15%) and School & Education (~19%) have the lowest cancellation rates, indicating comparatively fewer cancelled orders in these categories.

### 5.3 Discount Effect

**Business Question:** Does a higher discount lead to more orders, and which categories are more responsive to discounts?

**Analysis Performed:**
- Orders by Discount Level
- Average Discount Rate by Product Category

**Visual Evidence:**

![Orders by Discount Level](images/discount_effect1.png)

![Average Discount Rate by Product Category](images/discount_effect2.png)

**Key Findings:**

- Orders by Discount Level: Orders are heavily concentrated in the Above 50% discount category, which records a value of approximately 5.6, significantly exceeding all other discount tiers. Lower discount ranges (1–10% to 41–50%) remain below 0.5, indicating a strong concentration of orders in the highest discount bracket.

- Average Discount Rate by Product Category: Superstore records the highest average discount rate at approximately 1.13 (113%), followed by School & Education and Kids & Baby at around 0.56–0.57. Books has the lowest average discount rate at approximately 0.03 (3%), highlighting substantial variation in discount distribution across product categories.

### 5.4 Order Status Breakdown

**Business Question:** What percentage of orders are completed, canceled, refunded, or in other statuses?

**Analysis Performed:**
- Order Status Distribution
- Order Status Distribution by Product Category

**Visual Evidence:**

![Order Status Distribution](images/order_status1.png)

![Order Status by Category](images/order_status2.png)

**Key Findings:**
- Order Status Distribution: Only 42% of orders are completed, while 36% are cancelled and 12% are refunded. The remaining orders are primarily in the received status (~9%), with negligible percentages across other statuses. This indicates that a substantial proportion of orders do not reach successful completion, highlighting potential issues in the order fulfilment process.

- Order Status Distribution by Product Category: Soghaat records the highest completion rate at approximately 62%, indicating comparatively stronger order fulfilment performance. In contrast, Others has the highest cancellation rate (~64%), the lowest completion rate (~10%), and the largest received share (~21%), suggesting potential fulfilment and customer order-management challenges within this category.

### 5.5 Price Segment Analysis

**Business Question:** Do cheaper products sell more, or do expensive products generate more revenue?

**Analysis Performed:**
- Orders by Price Segment
- Revenue by Price Segment

**Visual Evidence:**

![Orders by Price Segment](images/price_segments1.png)

![Revenue by Price Segment](images/price_segments2.png)

**Key Findings:**
- Orders by Price Segment: Order volume is concentrated in the lower-priced segments, with Budget (Rs. 501–2K) recording approximately 154K orders and Low Price (Rs. 1–500) contributing around 124K orders. Premium (Rs. 10K–50K) follows with approximately 88K orders, while Very High (Rs. 50K+) accounts for only 14K orders. Zero/Free purchases contribute a negligible share of total orders, indicating stronger demand for lower-priced products.

- Revenue by Price Segment: Despite lower order volumes, Premium (Rs. 10K–50K) generates the highest revenue at approximately Rs. 2,000,000K, followed by Very High (Rs. 50K+) at around Rs. 1,400,000K. In comparison, Budget and Low Price segments generate approximately Rs. 500,000K and Rs. 300,000K, respectively. This highlights the greater revenue contribution of higher-priced products despite their lower sales volume.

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



![Pakistan E-Commerce Sales Dashboard](images/dashboard.png)


## 7. Repository Structure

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
│   └── all images in the readme shown.
│
└── README.md
```

*Replace the placeholder filenames with the actual filenames in your repository.*

## 8. Author

**Parvana Akbari**

GitHub: [Parvana Akbari](https://github.com/ParvanaAkbari1382)

---

*This project was developed as a practical data analytics project to apply data cleaning, exploratory analysis, and business intelligence visualization skills.*