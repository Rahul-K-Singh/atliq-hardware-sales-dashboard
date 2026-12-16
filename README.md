# AtliQ Hardware Sales Dashboard

Interactive Tableau dashboard on AtliQ Hardware sales (2017–2020). Data from Kaggle, stored in MySQL.

**Tech:** Tableau, MySQL

## ETL
- **Extract:** loaded raw SQL data (`db_dump.sql`) from the database.
- **Transform:**
  - removed negative sales (kept `sales_amount` from 1 to max)
  - standardized currency to INR
  - dropped New York and Paris (only 1-2 transactions, not useful)
  - formatted revenue in Indian number format, abbreviated month names
  - joined tables into a star schema
- **Load:** connected processed data to Tableau for analysis and visualization.

## Star schema
`transactions` is the fact table, linked to:
1. customers
2. date
3. markets
4. products

## Currency fix
`currency` column has both INR and USD. Calculated field:

```
IF [currency] = "USD" THEN [sales_amount] * 90
ELSE [sales_amount]
END
```

Future scope: use an API for live INR/USD rates instead of a fixed rate.

## Dashboard features
- Dynamic filters throughout (date, market/city, customer type)
- Revenue in Indian format, abbreviated months

## Insights
1. Delhi contributes the most revenue, by a large margin.
2. Revenue peaks in January, then fluctuates and mostly declines until August, with a small rise after, then falls again.

## Files
- `atliq_sales_dashboard.twb` – Tableau workbook
- `db_dump.sql` – MySQL dump of the dataset
