# Sales-Dashboard
# Mobile Sales Dashboard (Power BI)

An interactive Power BI dashboard for analysing mobile phone sales. It supports sales tracking, reporting and business decisions aimed at growing sales.

![Dashboard preview]([Snapshot of Dashboard.png](https://github.com/himanshi913/Sales-Dashboard/blob/main/Snapshot%20of%20Dashboard.png))

## Objective

To bring sales data into one view, so a business can track performance, compare cities, brands and models, and decide where to focus.

## What I did

I built this project by following a tutorial course. My work included:

- Cleaning the data with Power Query
- Creating DAX measures
- Designing the dashboard layout and charts

## Features

- **KPI cards:** total sales, total quantity, average sales and transactions
- **Filters:** month buttons and a brand slicer
- **Charts:**
  - Sales by city (treemap)
  - Quantity by day of the month (line chart)
  - Quantity by payment method (column chart)
  - Quantity by brand (pie chart)
  - Transactions by customer rating (funnel chart)
  - Quantity by mobile model (area chart)

## Key insights (all months)

| Measure | Value |
| Total sales | 769M |
| Total quantity | 19K |
| Average sales | 40K |
| Transactions | 4K |

- **Cities:** Delhi and Mumbai contribute the most sales.
- **Brands:** shares are close, from Apple at 20.53% to Xiaomi at 19.13%.
- **Models:** iPhone SE (1,430 units), Vivo Y51 (1,429) and OnePlus Nord (1,409) lead. Redmi 9 is lowest (1,128).
- **Payments:** UPI leads by quantity (5.0K), followed by debit card (4.8K), cash (4.7K) and credit card (4.7K).
- **Ratings:** 5 is the most common customer rating.
- **Days:** day 31 is lowest (424 units), likely because only some months have 31 days.

## Tools

- Power BI
- Power Query
- DAX
- Excel / CSV data

## How to use

1. Download the `.pbix` file from this repository.
2. Open it in Power BI Desktop.
3. Select a month or a brand to filter the dashboard.

## Author

**Himanshi Mandrai**

- [LinkedIn](https://www.linkedin.com/in/himanshi-mandrai-517a53458/)
- [GitHub](https://github.com/himanshi913)
