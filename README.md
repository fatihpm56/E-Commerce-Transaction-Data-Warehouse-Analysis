# E-Commerce Transaction Data Warehouse & Analysis

This project builds a simple ELT pipeline and a star-schema data warehouse from e-commerce transaction data using **PostgreSQL**, then uses it to answer business questions about transaction performance and customer behavior.

**Tools:** PostgreSQL (SQL), drawSQL (ERD), GitHub

**Dataset:** [ecommerce_transaction.sql](https://github.com/ikhsannur1996/store-procedure-assignment/blob/main/ecommerce_transaction.sql)

**Data period:** January 1, 2025 – March 28, 2025

---

## 1. Project Background

An e-commerce company generates large volumes of transaction data every day. In its initial state, all information (customers, stores, products, and transactions) is stored in **one large table** (`ecommerce_transaction`). This structure is hard to use for repeated analysis because:

- customer, store, and product data are duplicated on every transaction row,
- data formats are inconsistent (for example, mixed upper/lower case in email, gender, and city fields),
- transaction time is stored as a timestamp, which is less convenient for daily analysis.

To address this, the data is moved into a **staging** layer, cleaned, and then modeled into a **data warehouse** using a **star schema**, making it more efficient and consistent to analyze.

### Data Architecture

```
public.ecommerce_transaction        (source / raw)
        │
        ▼
stg.stg_raw_ecommerce_transaction   (raw copy in staging)
        │   transformation
        ▼
stg.stg_ecommerce_transaction       (cleaned data)
        │
        ▼
dwh.dim_user · dwh.dim_store · dwh.dim_product · dwh.fact_table
```

### Entity Relationship Diagram

![ERD](drawSQL-image-export-2026-07-09.webp)

| Table | Type | Contents |
|---|---|---|
| `fact_table` | Fact | `transaction_id`, `transaction_time`, `user_id`, `store_id`, `product_id`, `quantity`, `total_price` |
| `dim_user` | Dimension | `user_id`, name, email, phone, gender, age, city |
| `dim_store` | Dimension | `store_id`, store name, phone, city |
| `dim_product` | Dimension | `product_id`, product name, category, price |

---

## 2. Problem Statement, Analysis Objectives, and Business Problem

### Problem Statement
Transaction data sits in a single raw table that is not structured for analysis. As a result, the business team lacks a clear, measurable view of daily transaction performance and customer behavior.

### Analysis Objectives
1. Build a clean, reusable **staging → data warehouse** pipeline.
2. Design a **star schema** data model (1 fact table and 3 dimension tables).
3. Answer business questions with SQL on top of the data warehouse.

### Business Questions
1. What is the average daily transaction value?
2. What is the daily trend of total customer transactions?
3. Which customer made the most transactions?

---

## 3. Analysis

### 3.1 Data Understanding

- The source is the `ecommerce_transaction` table, with one row per transaction.
- Available columns cover **transaction** details (ID, time, quantity, total price), **user** details (name, email, phone, gender, age, city), **store** details (ID, name, phone, city), and **product** details (ID, name, category, price).
- Data types were checked via `information_schema.columns` before transformation.
- Data range: **January 1 – March 28, 2025**.

### 3.2 Data Preprocessing

All steps are in [`data preprocessing.sql`]

| Step | Description |
|---|---|
| 1. Raw staging | Copy the source data into `stg.stg_raw_ecommerce_transaction` so the original data stays untouched. |
| 2. Transformation | `transaction_time` is converted to a date in Asia/Jakarta time, and `user_email`, `user_gender`, `user_city`, `store_city`, and `product_category` are standardized to lowercase (`lower()`). The result is stored in `stg.stg_ecommerce_transaction`. |
| 3. Dimension tables | `dim_user`, `dim_store`, and `dim_product` are created with `SELECT DISTINCT` to remove duplicates. |
| 4. Fact table | `fact_table` holds the foreign keys and transaction measures: `quantity` and `total_price`, plus `transaction_status`. Primary and foreign keys are defined. |

### 3.3 Analysis and Insights

Only transactions with `transaction_status = 'Successful'` are analyzed: **676 of 2,000** rows (663 Pending, 661 Canceled). Dates use Asia/Jakarta time.

#### Insight 1: Average Transaction Value

- Successful sales total **1,110,706,830** across 87 days with at least one successful transaction.
- The daily average ranges from **631,243.85** (January 28, 2025; 5 transactions) to **4,249,460.50** (March 28, 2025; 1 transaction).

#### Insight 2: Daily Sales Trend

- The **highest** daily total was **29,293,831** on **March 7, 2025** (13 transactions).
- The **lowest** daily total was **2,771,620** on **March 15, 2025** (3 transactions).
- Daily counts are small, so single transactions can move the daily figures a lot.

#### Insight 3: Customers with the Most Transactions

- **`user_id = 22` and `user_id = 63`** are tied with **14 successful transactions** each, followed by `user_id = 70` with 13.

---

## 4. Recommendations and Actionable Insights

1. **Check why only about a third of transactions succeed.** Pending and Canceled make up 66% of rows. Break these down by payment and shipping method.
2. **Review what differs on high-sales days,** such as March 7, before planning promotions.
3. **Offer retention benefits to the most frequent customers** (`user_id` 22, 63, and 70).
4. **Extend the analysis** by product category, store, city, age, and gender.

---

## Project Limitations

- Results cover January 1 to March 28, 2025. The last day has only one successful transaction and may be incomplete.
- With 1 to 14 successful transactions per day, daily comparisons are not strong evidence of a trend.
- `dim_product` stores one price per product. A future price change would need price history.

---

## Repository Structure

```
├── README.md
├── data preprocessing.sql       # Staging, transformation, DWH, and analysis script
├── drawSQL-image-export-2026-07-09.webp  # Star schema ERD
```

## Author

**Fatih Putra M**
