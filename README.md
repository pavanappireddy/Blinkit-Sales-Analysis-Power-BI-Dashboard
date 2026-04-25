# Blinkit-Sales-Analysis-Power-BI-Dashboard

# Blinkit Sales Analysis — Power BI Dashboard

A fully branded, interactive Power BI dashboard analyzing **8,523 products across multiple outlet types, sizes, and locations** for Blinkit (India's Last Minute App) — uncovering sales patterns, item-type performance, fat content trends, and outlet-level profitability.

> **Business Problem:** Blinkit operates thousands of outlets across Tier 1, 2, and 3 cities with varying sizes and item mixes. This dashboard helps business stakeholders quickly identify which outlet types, locations, and product categories are driving the most sales — and where average ratings and item visibility need attention.

---

## Dashboard Preview

### Main Dashboard
![Blinkit Sales Dashboard](screenshots/dashboard.png)
*Fully branded dashboard with KPI cards, dynamic metric toggle, item type analysis, outlet performance matrix, and tier-based location breakdown*

### Bookmarks — Tier Filter Views
![Bookmarks](screenshots/bookmarks.png)
*Pre-filtered bookmark views for Default, Tier 1, Tier 2, and Tier 3 locations for quick storytelling*

---

## Key Insights

- **Total Sales: $1.20M** across 8,523 items with an average sale value of **$141 per item**
- **Supermarket Type 1 dominates** with $787.55K in total sales (65%+ of all revenue) and 5,580 items — the clear primary channel
- **Grocery Stores** have the highest item visibility (0.10) compared to all supermarket types (0.06), suggesting better shelf placement
- **Household and Dairy** are the top-performing item types at $149.42 and $148.50 avg sales respectively
- **Baking Goods** has the lowest average sales at $126.38 — a potential area for pricing or placement review
- **Tier 2 outlets** lead in average sales at $141.17, marginally outperforming Tier 3 ($140.94) and Tier 1 ($140.87) — location tier has minimal impact on avg sales
- **Outlet establishment peaked in 2018** at $205K before declining — worth monitoring for expansion strategy
- **Regular fat content items** slightly outperform Low Fat in average sales across all tiers
- **Average rating is 3.9** across all outlet types — consistent but with room for improvement

---

## Features

- **KPI Cards** — Total Sales, No of Items, Avg Sales, Avg Rating with branded color coding
- **Dynamic Metric Toggle** — Switch the entire dashboard view between Total Sales, Avg Sales, No of Items, and Avg Rating with one click
- **Fat Content Analysis** — Donut chart and bar chart breaking down Regular vs Low Fat performance by tier
- **Item Type Breakdown** — Horizontal bar chart ranking 16 item categories by selected metric
- **Outlet Establishment Timeline** — Area chart showing outlet growth from 2012 to 2022
- **Outlet Size Donut** — High, Medium, and Small outlet size distribution
- **Outlet Location Comparison** — Tier 1, 2, 3 performance bar chart
- **Outlet Type Matrix** — Conditional formatting table showing Total Sales, No of Items, Avg Sales, Avg Rating, and Item Visibility per outlet type
- **Bookmarks** — Pre-filtered views for Default, Tier 1, Tier 2, and Tier 3 for quick stakeholder storytelling
- **Sidebar Navigation** — Home, Dashboard, and Bookmarks page navigation

---

## DAX Measures

```dax
-- Total Sales
Total Sales = SUM(BlinkIT_Grocery_Data[Sales])

-- Average Sales
Avg Sales = AVERAGE(BlinkIT_Grocery_Data[Sales])

-- Average Rating
Avg Rating = AVERAGE(BlinkIT_Grocery_Data[Rating])

-- No of Items
No of Items = COUNTROWS(BlinkIT_Grocery_Data)

-- Item Visibility
Avg Visibility = AVERAGE(BlinkIT_Grocery_Data[Item Visibility])

-- Dynamic Metric Toggle (used in buttons)
Selected Metric =
SWITCH(
    SELECTEDVALUE('Metric Selector'[Metric]),
    "Total Sales", [Total Sales],
    "Avg Sales", [Avg Sales],
    "No of Items", [No of Items],
    "Avg Rating", [Avg Rating],
    [Total Sales]
)
```

---

## Data Model

| Column | Description |
|--------|-------------|
| Item Type | Product category (Household, Dairy, Snack Foods etc.) |
| Fat Content | Regular or Low Fat |
| Outlet Type | Supermarket Type 1/2/3 or Grocery Store |
| Outlet Size | High, Medium, or Small |
| Outlet Location Type | Tier 1, Tier 2, or Tier 3 city |
| Outlet Establishment Year | Year outlet was opened (2012–2022) |
| Sales | Total sales value per item |
| Rating | Customer rating per item |
| Item Visibility | Shelf visibility score (0–1) |

---

## Tools & Technologies

| Tool | Usage |
|------|-------|
| Power BI Desktop | Dashboard design, DAX measures, bookmarks, dynamic buttons |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI measures, dynamic metric toggle |
| Excel / CSV | Source data |

---

## Project Structure

```
blinkit-sales-analysis/
│
├── BlinkitDashboard.pbix        # Main Power BI report file
├── data/
│   └── BlinkIT_Grocery_Data.csv # Source dataset
├── screenshots/
│   ├── dashboard.png
│   └── bookmarks.png
└── README.md
```

---

## How to Run

1. Download and install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
2. Clone this repository:
   ```
   git clone https://github.com/pavanappireddy/blinkit-sales-analysis
   ```
3. Open `BlinkitDashboard.pbix` in Power BI Desktop
4. Data is already embedded — no additional setup needed

---

## Known Issues / Future Improvements

- [ ] Fix currency symbol from `$` to `₹` to correctly reflect Indian market data
- [ ] Expand truncated item type labels in the bar chart
- [ ] Add MoM sales trend for individual outlet types
- [ ] Add a product-level drill-through page

---

## Author

**Appireddy Pavan Kumar Reddy**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/pavanreddy14)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/pavanappireddy)
