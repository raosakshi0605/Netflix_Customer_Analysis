# 🎬 Netflix Customer Analytics

An end-to-end data analytics project on a sample customer dataset: data cleaning in Python, analysis in SQL, and interactive dashboards in Tableau.

**Live dashboards:** [Dashboard 1](https://public.tableau.com/app/profile/sakshi.yadav3929/viz/05_Netflix_Dashboard/Dashboard1) | [Dashboard 2](https://public.tableau.com/app/profile/sakshi.yadav3929/viz/05_Netflix_Dashboard/Dashboard2)

## 📊 Dashboard Preview

<p align="center">
  <img src="Dashboard1.png" alt="Netflix Dashboard 1" width="600">
</p>

<p align="center">
  <img src="Dashboard2.png" alt="Netflix Dashboard 2" width="600">
</p>

## 🎯 Objectives

- Understand customer distribution and subscription patterns
- Compare revenue across subscription plans
- Explore viewing behaviour and genre preferences
- Examine device usage and account status

## 💡 Key Findings

Based on 995 cleaned customer records:

| Plan | Customers | Total Monthly Fee |
|---|---|---|
| Premium | 347 | 225,203 |
| Standard | 327 | 163,173 |
| Basic | 321 | 47,829 |

- Premium and Basic have a similar number of customers, but Premium's monthly fees total nearly five times as much.
- 705 accounts are active, 198 cancelled and 92 paused.
- Romance (123), Thriller (118) and Sci-Fi (109) are the most common genres.
- Gaming consoles (216) and Smart TVs (213) are the most used devices.

The plan table counts all accounts, including paused and cancelled ones.

> **Note:** `Customer_Revenue` in the notebook, SQL queries and dashboards is currently calculated as `Monthly_Fee × Monthly_Sessions`, which overstates revenue. The table above uses `Monthly_Fee` only. A fix is planned.

## 🛠️ Tools & Technologies

| Tool | Used for |
|---|---|
| Python, Pandas, NumPy | Data cleaning and feature creation |
| Jupyter Notebook | Development |
| SQLAlchemy, PyMySQL | Loading the clean data into MySQL |
| MySQL | Analysis queries |
| Tableau | Dashboards |
| GitHub | Version control and documentation |

## 🧹 Data Cleaning

The raw file has **1,013 rows and 20 columns**. The clean file has **995 customer records**.

- Removed 5 duplicate rows
- Converted entries such as `N/A`, `NA` and blanks into proper missing values
- Trimmed extra spaces and standardised text casing
- Converted numeric and date columns to the correct data types
- Removed rows with invalid ages (outside 14–110) and missing or negative watch hours or monthly fees
- Filled missing payment method, device, genre and country with `Unknown`

## ⚙️ Feature Creation

| New column | Logic |
|---|---|
| `Customer_Revenue` | `Monthly_Fee × Monthly_Sessions` (see note above) |
| `Engagement_Score` | `Watch_Hours + Monthly_Sessions + Download_Count` |
| `Watch_Category` | Low, Medium, High or Very High, based on watch hours |
| `Active_Flag` | 1 if the account is active, otherwise 0 |

## 🗄️ SQL Analysis

The clean data is loaded into a MySQL table, `netflix_customers`, and queried for:

- Total and active customers
- Customers and revenue by subscription plan
- Popular genres
- Customers by country
- Device usage
- Average watch hours by plan
- Movies vs TV shows
- Top 10 customers by revenue
- Account status distribution

## ▶️ How to Run

1. Install the libraries: `pip install pandas numpy openpyxl sqlalchemy pymysql jupyter`
2. Create a MySQL database named `netflix_db`.
3. Open `02_Netflix_Analysis.ipynb`, add your own MySQL login details and run all cells.
4. Run `04_Netflix_db_queries.sql` in MySQL Workbench.
5. Open `05_Netflix_Dashboard.twbx` in Tableau.

## 📁 Repository Structure

```text
Netflix_Customer_Analysis/
├── 01_Netflix_Unclean_Data.xlsx
├── 02_Netflix_Analysis.ipynb
├── 03_Netflix_Clean_Data.csv
├── 04_Netflix_db_queries.sql
├── 05_Netflix_Dashboard.twbx
├── Dashboard1.png
├── Dashboard2.png
└── README.md
```

## 🚀 What I Learned

This was my first major integrated data analytics project. It helped me connect Python, SQL and Tableau in a single workflow, from raw data to dashboards.
