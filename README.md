# FreshKart Excel Sales Dashboard

## Project Overview
FreshKart is a grocery delivery business in Delhi NCR. Its order data was messy, so the owner could not trust the numbers. I cleaned the data, checked it, and built a sales dashboard in Excel.

## Business Questions
1. How much delivered revenue did we earn in each city and category?
2. How many orders were cancelled or returned?
3. Which records are wrong or incomplete?

## Data
- **Orders:** 1,000 rows (order ID, date, customer, city, product code, quantity, status)
- **Products:** 32 rows (code, name, category, price)
- Raw data is in the `Orders_Raw` and `Products_Raw` sheets.

## Problems Found and Fixed
- 40 duplicate orders and 3 duplicate products removed
- Extra spaces and wrong capital letters fixed
- "Delhi" and "New Delhi" combined into one city
- 42 problem records flagged (16 unknown product, 15 missing quantity, 11 missing price)

## Excel Skills Used
- Data cleaning: TRIM, PROPER, UPPER, IF, Remove Duplicates
- Lookups: XLOOKUP
- Reports: SUMIFS, COUNTIF, COUNTIFS
- PivotTables, PivotCharts and Slicers
- Dashboard design

## Key Results
- Delivered revenue: Rs 4,33,474
- Delivered orders (clean records): 801
- Cancellation rate: 7.9%
- Problem records: 42
- Top city: Noida | Top category: Dairy

## Dashboard
![Dashboard](dashboard.png)

## Sheets in the Excel File
| Sheet | What it has |
|---|---|
| Orders_Raw, Products_Raw | Original messy data |
| Orders_Clean, Products_Clean | Cleaned data with lookup formulas |
| Summary | Data check, revenue by city and category, status counts |
| Pivot sheets | Monthly sales, cancellations by city, top products, revenue by category |
| Card_Data | Numbers for the dashboard cards |
| Issue to fix | List of problem records |
| Report | Short written summary |
| Dashboard | Final dashboard with slicers |

## Files
- `FreshKart_Project_Sonali.xlsx`: final project with raw data, cleaned data, summary, PivotTables and dashboard
- `dashboard.png`: screenshot of the final dashboard

## Author
Sonali Kumari | B.Com, University of Delhi
