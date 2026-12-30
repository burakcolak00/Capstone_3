# Capstone 3: EmporiUm East Region Sales Analysis (Power BI)

| | |
| :--- | :--- |
| **Author** | Burak Colak |
| **Assigned Territory** | East Region — New York & Connecticut |
| **Regional Director** | Ana Jilani |
| **Time Period** | 2022–2025 |
| **Video Walkthrough** | [Watch the 10-Minute Demo Video](https://drive.google.com/file/d/1oP-dj5U-s_lOHdbLMEGs28ID8ZX8_E1T/view?usp=sharing) |

---

## Project Overview

This project analyzes four years of in-store sales performance (2022–2025) for **EmporiUm**, a virtual and brick-and-mortar student bookstore. Prepared for East Region Director **Ana Jilani** and the NY/CT territory and store managers, this Power BI report highlights regional revenue trends, category performance, top-selling general-audience books, and store-level benchmarks to support data-driven business decisions.

> **Scope Note:** Per EmporiUm's organizational structure (`Management Team`), Online Sales are managed under the West Region. This report focuses specifically on East Region in-store sales across all **20 New York and Connecticut store locations**.

---

## Key Insights

| Metric | Value |
| :--- | :--- |
| **Total East Region Revenue** | **$6.72M** (`$6,723,039.53`) |
| **Total Transactions** | **48,417** |
| **Average Transaction Value** | **$138.86** |
| **State Revenue Split** | **New York:** 64.4% (`$4.33M`, 12 stores) • **Connecticut:** 35.6% (`$2.39M`, 8 stores) |

* **Category Dominance:** **Technology & Accessories** accounts for **71.1%** (`$4.78M`) of total revenue, led by Laptops (`$2.54M`) and Tablets (`$1.20M`).
* **Top-Selling General Books:** Excluding textbooks, general-audience books generated **$110.51K** in revenue. The Top 10 titles totaled **$27,925.64**, led by *Harry Potter and the Sorcerer's Stone* (J.K. Rowling) and *The Art of War* (Sun Tzu).
* **Flagship Store Outliers:** **New York** (`$621.6K`) and **Rochester** (`$607.1K`) generate nearly double the revenue of the remaining 18 regional stores, which cluster between `$277K` and `$334K`.

---

## Report Structure

The Power BI report (`Colak_capstone3.pbix`) is styled with a custom executive theme (`EmporiUm_East_Theme.json`) and organized into three interactive pages with synced Year filtering and a top-right Page Navigator:

### Page 1 — East Region Sales Overview (NY & CT)
Executive KPI cards (`Total Sales`, `Total Transactions`, `Avg Sale`, `YoY Growth %`), a 4-year sales trend line chart, a NY vs. CT state share pie chart, and a store revenue breakdown.

### Page 2 — Product & Top-Selling Books Analysis
Revenue by category bar chart, Top 10 selling general-audience books with authors (excluding textbooks), and product/book KPI cards (`Tech & Accessories Share`, `General Books Revenue`, `Distinct Products Sold`).

### Page 3 — Store & Subcategory Performance *(Bonus)*
Deep-dive into all 20 NY/CT store locations, Top 10 product subcategories, state-level slicing, and a detailed **Store Performance Scorecard**.

---

## Data Cleaning & Modeling Highlights

* **Standardized State Names:** Replaced inconsistent state abbreviations (`NY`, `CT`) in `Store Locations` with full state names (`New York`, `Connecticut`) so all 20 East Region stores mapped accurately.
* **Fixed Broken Categories:** Removed the incomplete `Category` column from `Store Sales` and linked transactions to `Products` via `Prod Num` for 100% category coverage.
* **Parsed Bookstore Stock List:** Imported `book list.txt` using UTF-8 encoding, stripped ranking numbers and markdown asterisks, and split records into clean `Book Title` and `Author` columns.
* **Star Schema & DAX:** Built a dedicated `Calendar` table (2022–2025) linked to `Store Sales[Transaction Date]`, hid foreign keys in Model View, and created explicit DAX measures for KPIs and YoY growth.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Colak_capstone3.pbix` | Final Power BI Desktop report |
| `README.md` | Project documentation and walkthrough video link |
| `Colak_Capstone3_presentation.pptx` | Project presentation |

---

## How to View

1. Clone or download this repository and open **`Colak_capstone3.pbix`** in **Power BI Desktop**.
2. Or watch the full report walkthrough and data modeling demo here:
   [10-Minute Video
   Walkthrough](https://drive.google.com/file/d/1oP-dj5U-s_lOHdbLMEGs28ID8ZX8_E1T/view?usp=sharing).
