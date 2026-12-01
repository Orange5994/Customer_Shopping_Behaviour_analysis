# 1. Customer Shopping Behaviour Analysis

An end-to-end analytics project on 3,900 retail purchases: the data is cleaned in
Python, loaded into PostgreSQL, questioned with SQL, and presented in a Power BI
dashboard that a non-technical team can use on its own.

## 2. Table of Contents

1. [Project Title & Description](#1-customer-shopping-behaviour-analysis)
2. [Table of Contents](#2-table-of-contents)
3. [Project Overview](#3-project-overview)
4. [Features](#4-features)
5. [Screenshots / Demo](#5-screenshots--demo)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Project Structure](#8-project-structure)
9. [Installation & Setup](#9-installation--setup)
10. [Usage Guide](#10-usage-guide)
11. [API Documentation](#11-api-documentation)
12. [Database Schema](#12-database-schema)
13. [Testing](#13-testing)
14. [Security](#14-security)
15. [Contributing](#15-contributing)
16. [Contact & Acknowledgements](#16-contact--acknowledgements)

## 3. Project Overview

A retailer wants to know **who buys, how often and how much**, and whether
discounts and subscriptions actually change behaviour. This project takes a raw
transaction file and turns it into answers:

1. **Python** – explore the data, fix missing values, clean column names and add
   new features (age groups, purchase frequency in days).
2. **PostgreSQL** – load the clean table and answer the business questions in SQL.
3. **Power BI** – build an interactive dashboard of revenue, customers and products.
4. **Report** – summarise the findings for stakeholders (the PDF in this repo).

## 4. Features

- Missing review ratings filled with the median rating of each product category.
- Column names standardised (`purchase_amount`, `review_rating`, …).
- New features: `age_group` (4 quartile-based groups) and `purchase_frequency_days`.
- Redundant column removed (`promo_code_used` matched `discount_applied` on every row).
- Clean data written to PostgreSQL with SQLAlchemy.
- SQL answers to business questions (in `Business Question and Sql.docx`).
- Power BI dashboard (`Customer_Dashboard.pbix`) for revenue, segments and product performance.

## 5. Screenshots / Demo

The project write-up with charts and the dashboard is in
[`Customer-Shopping-Behavior-Analysis-Unlocking-Insights-with-Python-SQL-and-Power-BI.pdf`](Customer-Shopping-Behavior-Analysis-Unlocking-Insights-with-Python-SQL-and-Power-BI.pdf).
Open `Customer_Dashboard.pbix` in Power BI Desktop to use the dashboard itself.

## 6. Technology Stack

| Step | Tools |
|---|---|
| Data cleaning and feature engineering | Python, pandas, NumPy, Jupyter |
| Database | PostgreSQL, SQLAlchemy, psycopg2 |
| Analysis | SQL (aggregations, CTEs, window functions) |
| Visualisation | Power BI Desktop |

## 7. System Architecture

```text
customer_shopping_behavior.csv
        │  pandas: clean, impute, engineer features
        ▼
Customer_shopping_Behaviour.ipynb
        │  SQLAlchemy to_sql
        ▼
PostgreSQL  (database CUSTOMER_BEHAVIOUR, table customer)
        │  SQL business questions
        ▼
Power BI dashboard  ──▶  PDF report for stakeholders
```

## 8. Project Structure

```text
Customer_Shopping_Behaviour_analysis/
├── customer_shopping_behavior.csv          # raw data: 3,900 rows, 18 columns
├── Customer_shopping_Behaviour.ipynb       # cleaning, features, load to PostgreSQL
├── Business Question and Sql.docx          # business questions and their SQL
├── Customer_Dashboard.pbix                 # Power BI dashboard
├── Customer-Shopping-Behavior-...pdf       # project report
└── LICENSE
```

## 9. Installation & Setup

```bash
git clone https://github.com/Orange5994/Customer_Shopping_Behaviour_analysis.git
cd Customer_Shopping_Behaviour_analysis
pip install pandas numpy sqlalchemy psycopg2-binary jupyter
```

You also need PostgreSQL running locally and Power BI Desktop (Windows) for the dashboard.
Create an empty database named `CUSTOMER_BEHAVIOUR`.

## 10. Usage Guide

1. In the notebook, change the `read_csv` path to `customer_shopping_behavior.csv` in this folder.
2. Run all cells: the clean data is written to the `customer` table.
3. Run the queries from `Business Question and Sql.docx` in pgAdmin or `psql`.
4. Open `Customer_Dashboard.pbix`, point the data source at your database, and click **Refresh**.

## 11. API Documentation

Not applicable: this is an analysis project with no API.

## 12. Database Schema

Table `customer` (one row per purchase), created by the notebook:

| Column | Type | Notes |
|---|---|---|
| `customer_id` | integer | |
| `age`, `age_group` | integer, text | age group = Young Adult / Adult / Middle-aged / Senior |
| `gender` | text | |
| `item_purchased`, `category` | text | |
| `purchase_amount` | integer | USD |
| `location`, `size`, `color`, `season` | text | |
| `review_rating` | float | missing values filled per category |
| `subscription_status`, `shipping_type`, `payment_method` | text | |
| `discount_applied` | text | Yes / No |
| `previous_purchases` | integer | |
| `frequency_of_purchases`, `purchase_frequency_days` | text, integer | e.g. Weekly → 7 |

## 13. Testing

No automated tests. The notebook checks its own steps: null counts before and
after imputation, and that `promo_code_used` equals `discount_applied` before dropping it.

## 14. Security

Never commit database passwords. Read them from environment variables (section 11).
The dataset contains no real personal data.

## 15. Contributing

Suggestions are welcome: open an issue or a pull request.

## 16. Contact & Acknowledgements

- Author: **Sahil Kumar** · GitHub [@Orange5994](https://github.com/Orange5994)
- Dataset: a public customer shopping behaviour dataset used for practice.
