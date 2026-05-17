# Vendor Performance & Profitability Analytics

## 📌 Project Overview
This project is an **end-to-end data analytics solution** designed to simulate real-world vendor performance analysis in a retail and wholesale business environment (similar to companies like Amazon-style supply chain systems).

The project focuses on analyzing **vendor efficiency, profitability, inventory movement, and procurement patterns** using a full data analytics pipeline involving **SQL, Python, and Power BI**.

It follows a complete **ETL (Extract, Transform, Load) workflow**, from raw transactional data to business-ready insights and executive dashboards.

---

## 🎯 Business Problem
The objective is to optimize **vendor performance and supply chain efficiency** by answering key business questions:

- Which vendors contribute most to revenue and profit?
- Which brands are underperforming and need intervention?
- Does bulk purchasing reduce unit cost?
- How efficiently is inventory being utilized?
- Which vendors create inventory lock-in (unsold stock)?
- Is there a dependency risk on a small set of vendors?

---

## ⚙️ Tech Stack

- **Programming Language:** Python
- **Database:** SQLite
- **Query Language:** SQL
- **Data Processing:** Pandas, SQLAlchemy, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Business Intelligence:** Power BI
- **Statistical Analysis:** Hypothesis Testing, Confidence Intervals
- **Environment:** Jupyter Notebook

---

## 🔄 ETL Pipeline Architecture

### 1. Extract
- Imported multiple CSV files:
  - purchase data
  - sales data
  - vendor invoices
  - inventory tables
  - pricing data

### 2. Transform
- Cleaned and standardized data
- Handled missing values and inconsistencies
- Created aggregated vendor-brand level dataset
- Engineered business KPIs:
  - Gross Profit
  - Profit Margin
  - Stock Turnover
  - Sales/Purchase Ratio
  - Unsold Inventory Value

### 3. Load
- Stored processed data into **SQLite database**
- Created optimized summary tables for analysis and dashboarding

---

## 📊 Key Features & Analysis

### 🔹 Vendor Performance Analysis
- Identified top-performing and underperforming vendors
- Found that **top 10 vendors contribute ~66% of total purchases**

### 🔹 Profitability Analysis
- Computed gross profit and profit margins across vendors and brands
- Detected loss-making and high-margin segments

### 🔹 Inventory Optimization
- Analyzed stock turnover to detect slow-moving inventory
- Identified vendors with excess unsold stock (~$2.7M locked capital)

### 🔹 Pricing & Bulk Purchase Analysis
- Verified that bulk purchasing reduces unit cost by up to **72%**
- Evaluated pricing inefficiencies across vendors

### 🔹 Statistical Analysis
- Performed hypothesis testing on vendor performance
- Built confidence intervals for profit margin comparison
- Confirmed significant differences between vendor segments

---

## 📈 Power BI Dashboard

The final dashboard includes:

- KPI Metrics:
  - Total Sales
  - Total Purchase Value
  - Gross Profit
  - Unsold Inventory Value

- Visual Insights:
  - Top Vendors by Sales
  - Brand Performance Analysis
  - Vendor Contribution Distribution
  - Inventory Turnover Breakdown
  - Underperforming Vendor Identification

---

## 🧠 Key Insights

- Revenue and purchases are highly concentrated among a small group of vendors (~66%)
- Significant capital (~$2.7M) is locked in unsold inventory
- Bulk purchasing significantly reduces unit cost (economies of scale confirmed)
- Some low-selling brands still maintain high profit margins, indicating pricing inefficiencies
- Inventory turnover varies widely across vendors, highlighting operational inefficiencies

---

## ⭐ Outcome
This project demonstrates a **real-world, company-level data analytics workflow**, combining engineering, analytics, and business intelligence to support strategic decision-making in supply chain and vendor management.

---

## 👨‍💻 Author
**Tanishq Kashyap**  
