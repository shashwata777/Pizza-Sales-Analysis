# 🍕 Pizza Sales Analysis - Power BI & Data Analytics Project

An end-to-end data analytics and business intelligence project analyzing pizza sales performance from **January 2015 to December 2015**. This project utilizes **Power BI** and **Excel** to measure key performance indicators (KPIs), analyze customer purchasing behavior, evaluate category & size preferences, and identify top and bottom-selling pizzas to guide data-driven business decisions.

---

## 📌 Executive Summary & Key Metrics (KPIs)

- **Total Revenue:** `$817.86K`
- **Average Order Value (AOV):** `$38.38`
- **Total Pizzas Sold:** `49,574`
- **Total Orders:** `21,350`
- **Average Pizzas Per Order:** `2.32`

---

## 📊 Dashboard Overviews

### 1. Main Sales Performance Dashboard (Home)

![Pizza Sales Report - Home Dashboard](assets/home_dashboard.png)

#### Key Insights from Main Dashboard:
- **Busiest Days & Peak Times:**
  - Orders peak significantly on weekends, particularly **Friday evenings (~3.5K orders)** and **Saturday evenings (~3.2K orders)**.
- **Monthly Order Trends:**
  - Peak order volume occurs in **July (1,935 orders)** and **January (1,845 orders)**.
- **Category Sales Distribution (% of Sales):**
  - **Classic:** **26.91%** of revenue (14,888 pizzas sold) – *Highest contributor*
  - **Supreme:** **25.46%** of revenue (11,987 pizzas sold)
  - **Chicken:** **23.96%** of revenue (11,050 pizzas sold)
  - **Veggie:** **23.68%** of revenue (11,649 pizzas sold)
- **Size Sales Distribution (% of Sales):**
  - **Large (L):** **45.89%** of total revenue – *Drives maximum sales volume*
  - **Medium (M):** **30.49%** of total revenue
  - **Small (S):** **21.77%** of total revenue
  - **X-Large (XL):** **1.72%** of total revenue
  - **XX-Large (XXL):** **0.12%** of total revenue

---

### 2. Best & Worst Sellers Dashboard

![Pizza Sales Report - Best & Worst Sellers](assets/best_worst_sellers_dashboard.png)

#### Key Insights from Best & Worst Sellers:
- 🏆 **Top 5 Performers (Best Sellers):**
  - **By Revenue:** **The Thai Chicken Pizza** (~$43K), **The Barbecue Chicken Pizza** (~$43K), and **The California Chicken Pizza** (~$41K).
  - **By Quantity:** **The Classic Deluxe Pizza** (~2.5K units), **The Barbecue Chicken Pizza** (~2.4K units), and **The Hawaiian Pizza** (~2.4K units).
  - **By Total Orders:** **The Classic Deluxe Pizza** (~2.3K orders), **The Hawaiian Pizza** (~2.3K orders), and **The Pepperoni Pizza** (~2.3K orders).

- ⚠️ **Bottom 5 Performers (Worst Sellers):**
  - **By Revenue:** **The Brie Carre Pizza** (~$12K) and **The Green Garden Pizza** (~$14K).
  - **By Quantity:** **The Brie Carre Pizza** (490 units) and **The Mediterranean Pizza** (934 units).
  - **By Total Orders:** **The Brie Carre Pizza** (480 orders) and **The Mediterranean Pizza** (912 orders).

---

## 💡 Strategic Recommendations

1. **Staffing & Inventory Planning:** Increase staff scheduling and ingredient inventory on **Fridays and Saturdays** to meet peak weekend demand.
2. **Size & Category Focus:** Prioritize marketing and bundle deals around **Large (L) size** pizzas and **Classic category** items as they generate the highest revenue.
3. **Menu Optimization:** Re-evaluate underperforming items such as **The Brie Carre Pizza**. Consider promotional discounts, recipe adjustments, or replacing them with higher-margin alternatives.
4. **Off-Peak Campaigns:** Introduce targeted promotions during slower mid-year months (e.g., September & October) to boost order volume.

---

## 📁 Repository Structure

```
.
├── assets/
│   ├── home_dashboard.png                   # Screenshot of Main Dashboard
│   └── best_worst_sellers_dashboard.png     # Screenshot of Best/Worst Sellers Dashboard
├── pizza sales analysis.pbit                 # Power BI Dashboard Template File
├── pizza_sales_excel_file.xlsx               # Raw Excel Dataset (Transactions & Pizza details)
└── README.md                                 # Project Documentation
```

---

## 🛠️ Tools & Technologies Used

- **Power BI Desktop:** Data modeling, DAX measures, interactive visuals & dashboard creation.
- **Microsoft Excel:** Data storage, cleaning, and preliminary data analysis.
- **Git & GitHub:** Version control and project documentation repository.
