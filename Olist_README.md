# Olist sales engineering project

Can you calculate monthly merchandise sales and late delivery rates by Brazilian state without counting an order twice?

## First session

1. Double-click **Start Here.html** in Chrome or Edge. Select **orders** in the table map. Look for the ID that connects an order to its items, reviews and payments.
2. Open **Trace an order**. Predict how many rows two items and two payments will produce. Compare both join methods.
3. Open **SQL workspace**. Start with the 500-order practice sample. Try changing the status query to show only delivered orders. Use **Load all 9 CSVs** and select all files in `raw` together to query the complete snapshot. Queries run in memory. Save any SQL you want to keep before closing the page.
4. Read **Build the project**. Each stage includes a checkpoint you can open after trying the task.

## Your first pipeline

The `raw` directory contains only the nine original CSVs. Keep it unchanged. Each file describes a different part of the same marketplace. Read each into a separate table.

For [Microsoft Fabric](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-notebook-load-data), put those files in `Files/olist/raw` in a practice Lakehouse. Import `Olist_Fabric_Starter.ipynb` as a PySpark notebook and attach that Lakehouse as the default. It includes ingestion and validation code, a worked example, and exercises for you to complete. The example that saves a Delta table starts disabled.

If you use another platform, follow the same checkpoints with your preferred SQL or Spark tools. The browser lab uses SQLite. Use fixed-point decimals for currency in your pipeline.

## What to show in your portfolio

- A relationship diagram and an explanation of what each row represents.
- A repeatable load with checks for duplicate keys, missing links and incorrect totals.
- One table per order and another per order item. Explain how they answer different questions.
- A monthly state report with sales, order counts and late rates. Include a note on orders with missing delivery dates.
- A rerun log showing that loading the same batch twice leaves the totals unchanged.

## Source and scope

[Olist, Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). The original CSVs are unchanged. The lab includes a selected practice subset, summaries and an order example under the same license. The sample includes unusual cases on purpose. Use the full data for reporting. The underlying data is a historical snapshot. Incremental batches in this exercise are simulations.

The offline lab embeds [sql.js](https://github.com/sql-js/sql.js). Its MIT license is under **Software credits**.
