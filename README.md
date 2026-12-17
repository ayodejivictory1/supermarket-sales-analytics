# Freshmart Supermarket Sales Performance & Revenue Analysis

## Overview
This project analyzes retail transaction data for **Freshmart Supermarket** to evaluate overall revenue performance, branch contributions, product category demand, payment method preferences, and customer segment behavior across Q1 2026 (January–March).

## Dataset & Fields Analyzed
The dataset covers **100 orders** (`OrderID` 1001–1100) across **3 branches** and **3 product categories**, including:
- **Order & Date Details:** `OrderID`, `Date`, `Year`, `DAY`, `MONTH`
- **Location & Products:** `Branch` (Lagos, Ilorin, Abuja), `Category` (Beverages, Groceries, Toiletries), `Product` (9 distinct items including Soap, Malt, Rice, Sugar, Detergent, Beans, etc.)
- **Sales & Customer Metrics:** `Quantity`, `UnitPrice`, `Payment` (Card, Transfer, Cash), `CustomerType` (Member, Normal)

## Data Preparation & Transformation (Power Query)
- Verified column data types and confirmed **100% valid / 0% error / 0% empty** records across all fields.
- Extracted date attributes (`Year`, `DAY`, `MONTH`) from the transaction `Date` column to support day-of-week and monthly trend filtering.
- Standardized and renamed columns for clean data modeling and interactive slicing.

## Key Performance Summary & Insights
- **Headline KPIs:**
  - **Total Sales:** 1.04M
  - **Total Orders:** 100
  - **Total Quantity Sold:** 552 units
  - **Average Order Value (AOV):** 10.44K
  - **Highest Revenue Product:** Soap
- **Branch Performance:** **Lagos** leads branch revenue (~0.40M), followed closely by **Ilorin** (~0.30M) and **Abuja** (~0.30M).
- **Category Breakdown:** **Beverages** generated the highest revenue (**0.40M**), ahead of **Groceries** (**0.33M**) and **Toiletries** (**0.32M**).
- **Payment Channels:** **Card** accounted for the largest share of sales (**490K / 47%**), followed by **Transfer** (**319K / 31%**) and **Cash** (**236K / 23%**).
- **Customer Segments:** **Member** customers contributed slightly more revenue (**0.54M**) than **Normal** customers (**0.51M**).

## Dashboard Structure & Tools Used
- **Tool:** Microsoft Power BI (Power Query & Interactive Report View)
- **Report Pages:** `Dashboard`, `Insights`, and `Recommendations` with interactive slicers for `Branch`, `Product`, `CustomerType`, `Payment`, and `DAY`.
-
