<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/4e4f8a51-f854-4ec6-97d9-560831da2bc8" />

# E-Commerce Data Analysis Project

## Project Title

**E-Commerce Sales Data Analysis Dashboard using Power BI, SQL, Excel & Python**

---

# 1. Abstract

The E-Commerce Data Analysis project analyzes online sales transactions to understand customer behavior, product performance, revenue trends, and business growth. Interactive dashboards help businesses monitor KPIs, identify best-selling products, optimize sales strategies, and improve customer satisfaction.

---

# 2. Objectives

* Analyze overall sales performance.
* Identify top-selling products.
* Study customer purchasing behavior.
* Analyze regional sales.
* Evaluate profit and discounts.
* Build an interactive Power BI dashboard.

---

# 3. Technologies Used

| Technology                  | Purpose               |
| --------------------------- | --------------------- |
| MS Excel                    | Data Cleaning         |
| SQL                         | Data Querying         |
| Python (Pandas, Matplotlib) | Data Analysis         |
| Power BI                    | Dashboard Development |
| CSV Dataset                 | Sales Data            |

---

# 4. Dataset Features

| Column           | Description         |
| ---------------- | ------------------- |
| Order ID         | Unique Order Number |
| Order Date       | Purchase Date       |
| Customer Name    | Customer            |
| Customer Segment | Consumer, Corporate |
| Country          | Country             |
| State            | State               |
| City             | City                |
| Category         | Product Category    |
| Sub-Category     | Product Type        |
| Product Name     | Product             |
| Sales            | Sales Amount        |
| Quantity         | Units Sold          |
| Discount         | Discount Given      |
| Profit           | Profit Earned       |
| Shipping Mode    | Delivery Method     |

---

# 5. Project Workflow

```text
E-Commerce Dataset
        ↓
Data Cleaning
        ↓
SQL Analysis
        ↓
Python Analysis
        ↓
Power BI Dashboard
        ↓
Business Insights
```

---

# 6. KPIs

* Total Sales
* Total Profit
* Total Orders
* Total Customers
* Average Order Value
* Total Quantity Sold
* Profit Margin %
* Total Products

---

# 7. Dashboard Pages

## Page 1 – Sales Overview

* KPI Cards
* Monthly Sales Trend
* Total Orders
* Profit Trend

## Page 2 – Product Analysis

* Top Selling Products
* Category-wise Sales
* Sub-category Performance
* Product Profitability

## Page 3 – Customer Analysis

* Customer Segments
* Repeat Customers
* Top Customers
* Average Purchase Value

## Page 4 – Regional Analysis

* Sales by Country
* Sales by State
* Top Cities
* Shipping Mode Analysis

---

# 8. Dashboard Visualizations

| Visualization | Purpose            |
| ------------- | ------------------ |
| KPI Cards     | Business Summary   |
| Line Chart    | Monthly Sales      |
| Bar Chart     | Category Sales     |
| Pie Chart     | Customer Segments  |
| Donut Chart   | Shipping Mode      |
| Treemap       | Product Categories |
| Map           | Regional Sales     |
| Funnel Chart  | Order Status       |
| Scatter Chart | Sales vs Profit    |

---

# 9. SQL Queries

### Total Sales

```sql
SELECT SUM(Sales) AS TotalSales
FROM Orders;
```

### Total Profit

```sql
SELECT SUM(Profit) AS TotalProfit
FROM Orders;
```

### Top 10 Products

```sql
SELECT Product_Name,
SUM(Sales) AS Sales
FROM Orders
GROUP BY Product_Name
ORDER BY Sales DESC
LIMIT 10;
```

### Category-wise Sales

```sql
SELECT Category,
SUM(Sales) AS Sales
FROM Orders
GROUP BY Category;
```

### Regional Sales

```sql
SELECT State,
SUM(Sales) AS Sales
FROM Orders
GROUP BY State
ORDER BY Sales DESC;
```

---

# 10. Python Analysis

```python
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_csv("ecommerce.csv")

print(df.head())

sales = df.groupby('Category')['Sales'].sum()

sales.plot(kind='bar', figsize=(8,5))
plt.title("Sales by Category")
plt.xlabel("Category")
plt.ylabel("Sales")
plt.show()
```

---

# 11. Power BI Dashboard Layout

## Header

* Company Logo
* Dashboard Title
* Date Filter

## KPI Cards

* 💰 Total Sales
* 📈 Total Profit
* 🛒 Total Orders
* 👥 Customers
* 📦 Products
* 📊 Profit Margin

## Middle Section

* Monthly Sales Trend
* Category-wise Sales
* Sales by Region

## Bottom Section

* Top Products
* Customer Segment Analysis
* Shipping Mode
* Profit by Category

## Filters (Slicers)

* Year
* Month
* Category
* State
* Customer Segment
* Shipping Mode

---

# 12. Business Insights

* Technology products generate the highest revenue.
* Consumer customers contribute the largest share of sales.
* Some high-discount products reduce profitability.
* Sales peak during festive seasons and year-end promotions.
* Standard shipping is the most commonly used delivery method.
* A small number of customers contribute a significant portion of total revenue.

---

# 13. Future Enhancements

* Sales forecasting using Machine Learning.
* Customer churn prediction.
* Product recommendation system.
* Real-time dashboard with live database.
* Inventory optimization analysis.

---

# 14. Dashboard Wireframe

```text
---------------------------------------------------------------
| Logo | E-Commerce Sales Dashboard           Date Filter      |
---------------------------------------------------------------
| Sales | Profit | Orders | Customers | Quantity | Margin     |
---------------------------------------------------------------
| Monthly Sales Trend      | Sales by Category               |
---------------------------------------------------------------
| Sales by State (Map)     | Customer Segments (Donut)       |
---------------------------------------------------------------
| Top Products             | Top Customers                   |
---------------------------------------------------------------
| Profit by Category       | Shipping Mode                   |
---------------------------------------------------------------
```

---

# 15. Conclusion

The **E-Commerce Data Analysis Dashboard** provides a complete view of sales performance, customer behavior, product profitability, and regional trends. Built using **Excel, SQL, Python, and Power BI**, it enables businesses to make data-driven decisions and is an excellent portfolio project for aspiring data analysts and business intelligence professionals.
