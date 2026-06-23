# 🛒 Zepto Quick-Commerce SQL Analysis

**Tool:** PostgreSQL | **Domain:** Retail / E-Commerce | **Type:** End-to-End SQL Data Analysis Project

---

## 📌 Project Overview

This project performs a structured SQL analysis on Zepto's product catalog data — covering data exploration, cleaning, and business-driven querying. The goal is to extract actionable insights on pricing, stock availability, discounts, and inventory across product categories.

Zepto is one of India's fastest-growing quick-commerce platforms. This dataset contains SKU-level product information including pricing (MRP vs. discounted price), stock status, weight, and category.

---

## 🗂️ Dataset Schema

```sql
CREATE TABLE zepto (
    sku                    SERIAL PRIMARY KEY,
    category               VARCHAR(200),
    name                   VARCHAR(200) NOT NULL,
    mrp                    NUMERIC(10,2),
    discountpercent        NUMERIC(10,2),
    availablequantity      INTEGER,
    discountedsellingprice NUMERIC(10,2),
    weightingms            INTEGER,
    outofstock             BOOLEAN,
    quantity               INTEGER
);
```

| Column | Description |
|---|---|
| `sku` | Unique product identifier |
| `category` | Product category (14 distinct categories) |
| `name` | Product name |
| `mrp` | Maximum Retail Price (converted from Paisa → ₹) |
| `discountpercent` | Discount offered (%) |
| `availablequantity` | Units available in stock |
| `discountedsellingprice` | Final price after discount |
| `weightingms` | Product weight in grams |
| `outofstock` | TRUE / FALSE |
| `quantity` | Pack quantity |

---

## 🔍 Phase 1 — Data Exploration

```sql
-- Row count
SELECT COUNT(*) FROM zepto;

-- Sample records
SELECT * FROM zepto;

-- NULL check across all columns
SELECT * FROM zepto
WHERE category IS NULL OR name IS NULL OR mrp IS NULL
   OR discountpercent IS NULL OR availablequantity IS NULL
   OR discountedsellingprice IS NULL OR weightingms IS NULL
   OR outofstock IS NULL OR quantity IS NULL;

-- Distinct categories
SELECT DISTINCT category FROM zepto ORDER BY category;
-- Result: 14 unique categories

-- Stock availability count
SELECT outofstock, COUNT(sku) AS stock_count
FROM zepto
GROUP BY outofstock
ORDER BY stock_count DESC;

-- Products listed multiple times (duplicates by name)
SELECT name AS product, COUNT(sku) AS sku_count
FROM zepto
GROUP BY name
HAVING COUNT(sku) > 1
ORDER BY sku_count DESC;
```

**Key Findings:**
- 14 distinct product categories identified
- Multiple SKUs exist for the same product (different weights/variants)
- NULL values checked across all critical columns

---

## 🧹 Phase 2 — Data Cleaning

```sql
-- Identify zero-price records
SELECT name, mrp, discountedsellingprice
FROM zepto
WHERE mrp <= 0 OR discountedsellingprice <= 0
ORDER BY name;
-- Result: 1 invalid record found

-- Remove invalid records
DELETE FROM zepto
WHERE mrp <= 0 OR discountedsellingprice <= 0;

-- Convert prices from Paisa to Rupees
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedsellingprice = discountedsellingprice / 100.0;
```

**Cleaning Actions Taken:**
- Deleted 1 record with MRP = ₹0 (invalid entry)
- Converted `mrp` and `discountedsellingprice` from **Paisa → ₹** (divided by 100)

---

## 💼 Phase 3 — Business Questions & SQL Queries

### Q1 — Top 10 Best-Value Products by Discount %

```sql
SELECT DISTINCT name AS product, mrp, discountpercent
FROM zepto
ORDER BY discountpercent DESC
LIMIT 10;
```
> **Insight:** Identifies the most aggressively discounted products — useful for flash sale planning and promotional strategy.

---

### Q2 — High-MRP Out-of-Stock Products (MRP > ₹300)

```sql
SELECT DISTINCT name AS product, mrp
FROM zepto
WHERE outofstock = TRUE AND mrp > 300
ORDER BY mrp DESC;
```
> **Insight:** High-value products out of stock = direct revenue loss. Prioritizing restocking these SKUs can recover missed sales.

---

### Q3 — Estimated Potential Revenue by Category

```sql
SELECT category,
       SUM(discountedsellingprice * availablequantity) AS potential_revenue
FROM zepto
GROUP BY category
ORDER BY potential_revenue DESC;
```
> **Insight:** Reveals which categories hold the most monetizable inventory — guides procurement and marketing budget allocation.

---

### Q4 — Expensive Products (MRP > ₹500) with Low Discount (< 10%)

```sql
SELECT DISTINCT name AS product, mrp, discountpercent
FROM zepto
WHERE mrp > 500 AND discountpercent < 10
ORDER BY mrp DESC, discountpercent DESC;
```
> **Insight:** Premium products with little discount — a signal for either a pricing power advantage or a potential churn risk if competitors offer better deals.

---

### Q5 — Top 5 Categories by Average Discount

```sql
SELECT category, ROUND(AVG(discountpercent), 2) AS avg_disc
FROM zepto
GROUP BY category
ORDER BY avg_disc DESC
LIMIT 5;
```
> **Insight:** Categories with the highest average discounts may be driving traffic but eroding margins — worth reviewing for profitability.

---

### Q6 — Price Per Gram (Value-for-Money Analysis)

```sql
SELECT DISTINCT name AS product,
       weightingms,
       discountedsellingprice,
       ROUND(discountedsellingprice / weightingms, 2) AS per_gms_price
FROM zepto
WHERE weightingms > 100
ORDER BY per_gms_price ASC;
```
> **Insight:** Helps customers (and buyers) identify the most cost-efficient products by unit weight — useful for category benchmarking.

---

### Q7 — Product Weight Segmentation (Low / Medium / Bulk)

```sql
SELECT name AS product,
       weightingms,
       CASE
           WHEN weightingms < 1000 THEN 'Low'
           WHEN weightingms < 5000 THEN 'Medium'
           ELSE 'Bulk'
       END AS weight_category
FROM zepto
ORDER BY weightingms DESC;
```
> **Insight:** Segmenting by weight supports logistics planning — bulk products require different storage, packing, and delivery handling.

---

### Q8 — Total Inventory Weight (kg) per Category

```sql
SELECT category,
       SUM(weightingms * availablequantity) / 1000 AS inventory_kg_per_category
FROM zepto
GROUP BY category
ORDER BY inventory_kg_per_category DESC;
```
> **Insight:** Calculates the physical inventory load per category in kilograms — critical for warehouse capacity planning and supply chain management.

---

## 📊 Summary of Insights

| # | Business Question | Key Finding |
|---|---|---|
| 1 | Top discount products | Identified top 10 deals for promotions |
| 2 | Out-of-stock premium items | High-MRP SKUs offline = revenue risk |
| 3 | Revenue by category | Ranked categories by monetizable inventory |
| 4 | Premium low-discount products | Pricing power or competitive vulnerability |
| 5 | Highest avg discount categories | Margin erosion risk analysis |
| 6 | Price per gram | Value-for-money product benchmarking |
| 7 | Weight segmentation | Logistics and fulfillment planning |
| 8 | Inventory weight by category | Warehouse capacity planning |

---

## 🛠️ Tools & Skills Used

- **PostgreSQL** — DDL, DML, DQL
- **SQL Concepts** — Aggregations, GROUP BY, HAVING, CASE WHEN, DISTINCT, Subqueries, Data Cleaning
- **Domain Knowledge** — Retail pricing, inventory management, quick-commerce operations

---

## 🚀 How to Run

1. Clone this repository
2. Import the dataset into MySQL Workbench
3. Run `zepto_create_table.sql` to set up the schema
4. Run `zepto_analysis.sql` for all exploration, cleaning, and business queries

---

## 👤 Author

**Krunal** | Sales & Business Development → Data Analytics  
📍 Pune, Maharashtra  
🔗 [LinkedIn](#) | 📧 krunalkatkar5@gmail.com

---

*This project is part of my portfolio as I transition from B2B technical sales into data analytics — combining domain knowledge of industrial/retail operations with SQL skills.*
