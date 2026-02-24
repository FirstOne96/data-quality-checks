![DB](https://img.shields.io/badge/DB-SQLite-blue)
![Data](https://img.shields.io/badge/data-eCommerce-orange)
![Status](https://img.shields.io/badge/status-demo-green)

# E-Commerce Data Quality Assessment

## 👀 Overview
This repository contains the design and implementation of 5 Data Quality (DQ) checks for the E-Commerce Data dataset. The goal is to ensure the raw transactional data is reliable for downstream analytics, specifically for metrics like Total Revenue, Average Order Value (AOV), and Customer Lifetime Value (CLV).

## ⚡️ Methodology
The DQ checks were written in standard SQL and tested locally using SQLite. Each query is designed to profile the data by returning the count and percentage of **violating records**. 

## 🖥 How to Run Locally
This repository does not contain the raw data or the SQLite database file to adhere to Git best practices. To execute these checks:
1. Download the raw CSV from [Kaggle E-Commerce Data](https://www.kaggle.com/datasets/carrie1/ecommerce-data).
2. Load the CSV into your preferred local database (e.g., SQLite, DuckDB, or PostgreSQL).
3. Execute the queries found in `checks.sql`.

---

## 🎯 Data Quality Checks

### 1. Inconsistent Quantity
* **What it verifies:** Ensures that negative quantities only occur for cancellations (`InvoiceNo` starts with 'C'), and normal sales have positive quantities.
* **DQ Dimension:** Consistency
* **Severity:** **Critical** (Breaks inventory and sales volume calculations).
* **Result:** Found 1,336 rows (0.25%) violating this rule.
<img width="769" height="58" alt="image" src="https://github.com/user-attachments/assets/913c1244-0a5c-4cb6-92be-a2a6cc6e5945" />
  

### 2. Non-Positive Unit Price
* **What it verifies:** Ensures products are sold for a valid price (> 0).
* **DQ Dimension:** Validity / Accuracy
* **Severity:** **Critical** (Directly impacts financial reporting and Revenue).
* **Result:** Found 2,517 rows (0.46%) with zero or negative prices.
<img width="731" height="59" alt="image" src="https://github.com/user-attachments/assets/17279b9c-fa0c-4a6a-92fe-a8c1bfba1e25" />


### 3. Missing Customer ID
* **What it verifies:** Checks if the transaction is linked to a registered customer.
* **DQ Dimension:** Completeness
* **Severity:** **Warning** (Guest checkouts legitimately lack a CustomerID and should still count toward total revenue, but must be filtered out for CLV models).
* **Result:** Found 135,080 rows (24.93%) missing a Customer ID.
<img width="707" height="62" alt="image" src="https://github.com/user-attachments/assets/2f887de1-eae1-4f0f-b99b-7481e6b000a4" />


### 4. Duplicate Invoice Lines
* **What it verifies:** Catches pipeline errors or front-end glitches that duplicated a transaction line entirely.
* **DQ Dimension:** Uniqueness
* **Severity:** **Critical** (Duplicates artificially inflate every single metric).
* **Result:** Found 4,882 duplicate rows based on exact matches across all core columns.
<img width="325" height="61" alt="image" src="https://github.com/user-attachments/assets/873e2952-5ad8-4aad-a5b0-fe8f05abef98" />


### 5. Missing Product Description
* **What it verifies:** Ensures every transaction includes a human-readable product description.
* **DQ Dimension:** Completeness
* **Severity:** **Warning** (Product-level dashboards will show blanks, though total revenue can still be calculated using the StockCode).
* **Result:** Found [Insert your count here] rows ([Insert % here]%) violating this rule.
<img width="811" height="63" alt="image" src="https://github.com/user-attachments/assets/4a212b82-423c-4f00-adb5-a70003bbd0ca" />

---

## 📞 Contact:
Andrii Kozlov - andrijkozlov96@gmail.com  | https://t.me/AndrewKozz | https://www.linkedin.com/in/andrii-kozlov96<br>

