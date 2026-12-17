# Dealership Management System (SQL Server)

A SQL Server database for managing a car dealership. It stores [vehicles, customers, sales and staff, change this to match yours].

## What is in this repository

- `database-system.sql` : one script that creates all the tables and adds sample data.

## Tables

| Table | What it stores |
|---|---|
| [Vehicles] | [make, model, year, price, status] |
| [Customers] | [name, phone, email] |
| [Sales] | [which customer bought which vehicle, date, amount] |
| [Your other table] | [what it stores] |

## How to run it

1. Open SQL Server Management Studio (SSMS).
2. Create an empty database named `DealershipDB`.
3. Open `dealership-system.sql` (File, then Open, then File).
4. Make sure that database is selected, then click **Execute**.

## Example queries

```sql
-- All vehicles still available for sale
SELECT * FROM [Vehicles] WHERE [Status] = 'Available';

-- Total sales amount
SELECT SUM([Amount]) AS TotalSales FROM [Sales];
```

## Notes

All data in this repository is made up and used for demonstration only.

## Built with

SQL Server, SQL Server Management Studio
