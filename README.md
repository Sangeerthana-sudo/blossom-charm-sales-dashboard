# Blossom & Charm: E-commerce Sales Dashboard (Power BI)

**Level:** Intermediate · **Tools:** Power BI Desktop, Power Query, DAX

An interactive sales dashboard for a girls' accessories e-commerce brand. It shows revenue, profit, best products and the acquisition channels that bring the most revenue.

> **Data note:** The data is synthetic practice data generated for learning. It is not real company data.

![Dashboard](https://github.com/Sangeerthana-sudo/blossom-charm-sales-dashboard/commit/9ea756697617fbbb50bb685c938b638cc22f9316)

## Business questions
1. What are the monthly revenue and profit?
2. Which categories and products earn the most profit?
3. Which acquisition channel (Instagram, WhatsApp, Website, Referral) brings the most revenue?

## Key results (delivered orders only)
| KPI | Value |
|-----|-------|
| Revenue | about 1.88M INR |
| Profit | about 985K INR |
| Profit margin | about 53% |
| Orders | 2,727 |
| Average order value | about 688 INR |

## Dataset (`data/`)
| File | Rows | Columns |
|------|------|---------|
| p1_orders.csv | 3,000 | OrderID, OrderDate, CustomerID, ProductID, Quantity, DiscountPct, PaymentMode, Status |
| p1_products.csv | 17 | ProductID, ProductName, Category, UnitCost_INR, UnitPrice_INR |
| p1_customers.csv | 400 | CustomerID, CustomerName, City, JoinDate, AcquisitionChannel |

## Method
1. **Load** the three CSV files with Power Query.
2. **Clean:** set data types, keep only `Delivered` orders (removes Returned and Cancelled), remove duplicate OrderIDs.
3. **Date table** built with DAX `CALENDAR` and marked as the date table.
4. **Star schema:** Orders (fact) linked many-to-one to Products, Customers and Date, single direction.
5. **Measures:**
```
Revenue = SUMX(Orders, Orders[Quantity] * RELATED(Products[UnitPrice_INR]) * (1 - Orders[DiscountPct] / 100))
Cost = SUMX(Orders, Orders[Quantity] * RELATED(Products[UnitCost_INR]))
Profit = [Revenue] - [Cost]
Profit Margin = DIVIDE([Profit], [Revenue])
Orders Count = DISTINCTCOUNT(Orders[OrderID])
Avg Order Value = DIVIDE([Revenue], [Orders Count])
```
6. **Visuals:** 5 KPI cards, monthly revenue line, revenue by category, top 6 products by profit (Top N filter), revenue by channel, slicers for year, city and payment mode.

## Skills demonstrated
Power Query cleaning · star-schema modelling · DAX measures · KPI cards and slicers · dashboard layout

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open [`Project1_BlossomCharm.pbix`](https://github.com/Sangeerthana-sudo/blossom-charm-sales-dashboard/blob/main/Blossom%20Charm.pbix).
3. If a data-source error appears: Home > Transform data > Data source settings > Change Source, and point to the `data/` folder.

## Repository structure
```
├── README.md
├── Project1_BlossomCharm.pbix
├── images/dashboard.png
└── data/
```

## Author
Kichu (Sangeerthana Parayi) · LinkedIn: linkedin.com/in/sangeerthana-parayi-834917243
