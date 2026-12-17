# Sales datasets

The [Sales Raw Data](Sales%20Raw%20Data/) folder contains 10 standalone datasets for exploring sales, pricing, and purchasing patterns. Each file has its own schema. Treat order, product, and customer IDs as local to each dataset.

## Dataset guide

Row counts exclude headers. Date ranges use the order or transaction date where available. The BMW file reports years only.

| File | Rows | Date range | What you can explore |
| --- | ---: | --- | --- |
| [BMW_Car_Sales.csv](Sales%20Raw%20Data/BMW_Car_Sales.csv) | 50,000 | 2010–2024 | Sales volume by model, region, and fuel type |
| [Coffee_Shop_Sales.csv](Sales%20Raw%20Data/Coffee_Shop_Sales.csv) | 149,116 | Jan–Jun 2023 | Units sold by store, product, and hour |
| [Ecommerce_Transactions.csv](Sales%20Raw%20Data/Ecommerce_Transactions.csv) | 536,350 | Dec 2018–Dec 2019 | Net quantities by product, customer, and country |
| [Global_Sales.csv](Sales%20Raw%20Data/Global_Sales.csv) | 100 | Feb 2010–May 2017 | Revenue, cost, and profit by region and sales channel |
| [India_Retail_Sales.csv](Sales%20Raw%20Data/India_Retail_Sales.csv) | 20,000 | Jan 2023–Dec 2025 | Discounts and profit by city, category, and channel |
| [Online_Marketplace_Sales.csv](Sales%20Raw%20Data/Online_Marketplace_Sales.csv) | 240 | Jan–Aug 2024 | Revenue by region, product category, and payment method |
| [Pizza_Sales.csv](Sales%20Raw%20Data/Pizza_Sales.csv) | 48,620 | Jan–Dec 2015 | Order size, popular pizzas, and peak hours |
| [Retail_Transactions.csv](Sales%20Raw%20Data/Retail_Transactions.csv) | 1,000 | Jan 2023–Jan 2024 | Spending by age group and product category |
| [Superstore_Sales.csv](Sales%20Raw%20Data/Superstore_Sales.csv) | 9,800 | Jan 2015–Dec 2018 | Sales by segment and time from order to shipment |
| [Walmart_Weekly_Sales.csv](Sales%20Raw%20Data/Walmart_Weekly_Sales.csv) | 6,435 | Feb 2010–Oct 2012 | Weekly sales across 45 stores during holiday and non-holiday weeks |

## Import notes

- **Delimiter** — All files use UTF-8 and have a header row. Choose a pipe (`|`) for `Coffee_Shop_Sales.csv` and a comma for the other nine files. Keep double-quote handling enabled for fields such as pizza ingredients that contain commas.
- **Dates** — Ecommerce and Global use month/day/year. Superstore uses day/month/year and Walmart uses day-month-year. Pizza mixes `D/M/YYYY` and `DD-MM-YYYY` in `order_date`. Import that column as text, replace `/` with `-`, then parse it as day-first. The remaining dated files use `YYYY-MM-DD`.
- **Order counts** — A single order can span several rows. Count distinct `order_id` values in Pizza and distinct `Order ID` values in Superstore. For example, the 48,620 pizza line items represent 21,350 orders.
- **Net quantities** — Ecommerce includes negative `Quantity` values. Keep them when calculating net units and import `TransactionNo` as text to preserve prefixes such as `C`.

## Example — which coffee shop sold the most units?

Import `Coffee_Shop_Sales.csv` using the pipe delimiter. In a spreadsheet pivot table, put `store_location` in **Rows** and `transaction_qty` in **Values**. Choose **Sum** and sort from largest to smallest.

| Store | Units sold |
| --- | ---: |
| Lower Manhattan | 71,742 |
| Hell's Kitchen | 71,737 |
| Astoria | 70,991 |

Lower Manhattan led by just five units. Counting rows would measure transactions, since a single purchase can include multiple units.
