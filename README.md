# 📊 E-commerce Sales & Customer Analytics: Finding Where Profit Is Made and Lost

**MySQL · SQL · Power BI · DAX**

![Dashboard preview](screenshots/overview.png)

---

## 📖 Introduction

An online home-goods retailer could see its total sales, but not where profit was being made or lost. Its data sat in four separate files, and it was messy: duplicate orders, missing prices and inconsistent product categories.

This project turns those raw files into a clean, trusted dataset and an interactive Power BI dashboard. It uses **MySQL, SQL and Power BI** to analyse two years of sales (about **$1.88M** from **8,456 completed orders**) and surface the issues a manager should act on: product returns, discount impact and weak acquisition channels.

## ❓ Problem Statement

Leadership needed answers to four questions:

1. How are revenue and profit trending, and what drives the seasonal peak?
2. Which products and categories earn the most, and which have a returns problem?
3. Which acquisition channels and customer segments are actually valuable?
4. Are discount codes paying for themselves?

## 🎯 Objectives

- Clean and model four raw CSV files in MySQL
- Define one consistent set of business metrics (revenue, profit, return rate)
- Analyse sales, products, customers and promotions with SQL
- Build an interactive Power BI dashboard that answers the four questions above
- Turn the findings into practical recommendations

## 🗂️ Dataset

Four CSV files from Kaggle covering two years of online home-goods orders (1 Jan 2024 to 31 Dec 2025).

| Table | Rows | What it holds |
|---|---|---|
| `customers` | 3,600 | Signup date, state, acquisition channel |
| `products` | 90 | Name, category, list price, unit cost |
| `orders` | 9,207 (after removing duplicates) | Date, status, payment method, discount code, shipping fee |
| `order_items` | 15,608 | Quantity, unit price and discount for each product in an order |

## 🛠️ Tools & Technologies

| Tool | Used for |
|---|---|
| **MySQL 8** | Database design, data cleaning, views |
| **SQL** | CTEs, window functions (`LAG`, `NTILE`, `ROW_NUMBER`), joins, aggregation |
| **Power BI Desktop** | Data modelling and interactive dashboard |
| **DAX** | Measures for growth, margin, return rate and retention |

## 🔄 Project Workflow

### 1️⃣ Data cleaning and modelling in MySQL

| Problem found | What I did |
|---|---|
| 38 exact duplicate rows in `orders.csv` | Skipped on import using a primary key, leaving 9,207 unique orders |
| Dates stored as text (DD-MM-YYYY) | Converted to real dates with `STR_TO_DATE` |
| Product categories in 24 spelling variants for 8 real categories (`Kitchen`, `kitchen`, `KITCHEN`) | Trimmed and standardized the spelling |
| Empty text in the discount code and price columns | Converted to proper `NULL` values |
| 199 order lines with a missing price | Filled from the list price. Prices rose exactly 5% on 1 Jan 2025, so 2025 lines use list price × 1.05. Filled rows are flagged |
| Windows line endings in three files | Handled in the import so no hidden characters remain |

I also defined primary and foreign keys, so every order links to a real customer and every order line links to a real order and product.

### 2️⃣ Business rules in SQL views

- **Net revenue** = quantity × unit price − discount
- **Only completed orders** count as revenue. Returned and canceled orders are analysed separately.
- `v_order_lines` (one row per product in an order) and `v_orders` (one row per order) apply these rules once, so every query and the dashboard use identical logic.

### 3️⃣ Analysis in SQL

| Area | Techniques |
|---|---|
| Trends | Month-over-month and year-over-year growth with `LAG` |
| Products | Category profit, Pareto (80/20) analysis, return rate by category |
| Customers | RFM segmentation with `NTILE`, cohort retention, conversion by channel |
| Discounts | Margin and basket size with and without each discount code |

### 4️⃣ Dashboard in Power BI

A star-schema style model with two fact views (orders and order lines), customer and product dimensions, and a date table. DAX measures count only completed orders and handle year-over-year growth, margin, return rate and retention.

## 📁 Repository Structure

```
wayfair-ecommerce-sales-analytics/
├── import_data.sql                         # Creates tables, loads and cleans the CSV files
├── analysis.sql                            # Quality checks, KPIs, analysis queries, Power BI views
├── dax_measures.md                         # Every DAX measure and calculated table
├── Wayfair_Sales_Analytics_Dashboard.pbix  # Power BI report
├── screenshots/                            # Dashboard images
└── README.md
```

## 📊 Dashboard Overview

### 1. Overview
KPI cards, monthly revenue for both years (showing the November peak) and the order status mix.

<img width="1326" height="737" alt="image" src="https://github.com/user-attachments/assets/f20d16dd-ba22-48c5-bcea-f409aabcb428" />



### 2. Products
Revenue by category, return rate by category and the top products by profit.

<img width="1322" height="740" alt="image" src="https://github.com/user-attachments/assets/50cab000-7e69-4b7b-b29e-ae541a7474dd" />


### 3. Customers
Channel quality, RFM segments, a cohort retention heatmap and top customers.

<img width="1327" height="742" alt="image" src="https://github.com/user-attachments/assets/0ef95e7c-aad6-4267-9205-cab370f16fdf" />


### 4. Promotions & Discount Impact
A waterfall from gross revenue to gross profit, discount rate by month, and margin by discount code.

<img width="1325" height="741" alt="image" src="https://github.com/user-attachments/assets/1ce52efa-efd9-4b15-8906-668be80fa884" />


### 5. Product Detail (drill-through)
A hidden page that opens when you right-click a product on the Products page.

<img width="1326" height="740" alt="image" src="https://github.com/user-attachments/assets/6bd67120-1cb7-4835-b526-1f98808cc830" />


## 💡 Key Insights

| # | Insight |
|---|---|
| 1 | **Scale:** $1.88M net revenue, an average order of $222.56 and a 49.2% gross margin |
| 2 | **Growth:** 2025 revenue grew 21% over 2024 ($0.85M to $1.03M), partly because of a 5% price rise in January 2025 |
| 3 | **Seasonality:** November and December are the peak months, but discounts rise from under 2.5% of sales to 6.4–7.6% |
| 4 | **Holiday discount:** `HOLIDAY20` accounts for about two-thirds of all discounts ($30.4K of $45.3K). Its orders average $169 against $230 without a code, with 38% margin against 50.4% |
| 5 | **Furniture returns:** the largest category (about $323K) is returned 12.1% of the time, against roughly 4–5% elsewhere |
| 6 | **Channels:** paid social converts only 44% of signups and earns $287 per signup, against 68% and $747 for referral |
| 7 | **Customers:** about 17% of buyers ("Champions") produce about 36% of revenue, and "At Risk" customers represent about $624K of past revenue |
| 8 | **Catalogue:** 51 of 90 products generate 80% of revenue |

## ✅ Recommendations

- **Investigate Furniture returns by product** (quality, descriptions, sizing, packaging) before scaling the category.
- **Test a smaller or targeted holiday discount**, since `HOLIDAY20` lowers both basket size and margin.
- **Review paid social spend** against its cost per signup, and grow the referral channel.
- **Run a win-back campaign** for "At Risk" customers.
- **Start collecting** return reasons and advertising spend, so returns and return on spend can be measured directly.

## ⚠️ Limitations

- The data covers two years, so customer lifetime value is understated for recent signups.
- There is no advertising cost in the data, so channels are compared on conversion and revenue per signup, not return on spend.
- The data cannot separate the holiday discount's effect from normal holiday demand, so its causal impact is not measured.
- A few customers placed 49–75 orders (about 20 times the average buyer), which may mean resellers or test records. They were kept in the data.
- RFM segment sizes can shift by a few customers between runs because tied customers are bucketed differently.

## 🚀 How to Run

1. Create an empty database and connect: `mysql --local-infile=1 -u root -p your_database_name`
2. Download the four CSV files from Kaggle and edit the file paths in `import_data.sql`. Then run `source import_data.sql;`
3. Run `source analysis.sql;`
4. Open the `.pbix` file in Power BI Desktop. Install MySQL Connector/NET first, then point the data source at your own server and database.

## 🏁 Conclusion

This project takes raw, messy order data to a decision-ready dashboard. It shows where a retailer's profit is made and lost, and the three issues that stand out most are the Furniture return rate, the margin cost of the holiday discount, and the weak value of paid social signups.

## 👤 Author

**Shantanu Shrotri**
📧 [shantanu.shrotri@gmail.com](mailto:shantanu.shrotri@gmail.com)
🔗 [LinkedIn](https://www.linkedin.com/in/shantanu-shrotri/) · 💻 [GitHub](https://github.com/Shantanu4103)
