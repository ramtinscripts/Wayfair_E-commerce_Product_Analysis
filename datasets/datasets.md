# Dataset Setup

Download the four source CSV files from:

https://www.datacareerschool.com/datalabs/ecommerce-sales-analysis

Required tables:

- `dbo.customers`
- `dbo.orders`
- `dbo.order_items`
- `dbo.products`

## Import with SQL Server Management Studio

1. Create a new project database.
2. Right-click the database in SSMS.
3. Choose **Tasks → Import Flat File**.
4. Import each CSV using the corresponding table name shown above.
5. In the **Modify Columns** step, enable **Allow Nulls** for all columns in each of the four tables.
6. Select the same database from the SSMS database dropdown.
7. Run the SQL scripts from `01` through `07` in order.

The CSV files are intentionally excluded from the ZIP and should not be
committed to the public repository.
