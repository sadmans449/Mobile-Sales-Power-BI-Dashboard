# Mobile Sales Power BI Dashboard

An interactive dashboard analysing mobile sales across cities, brands, payment methods and months.

![Dashboard](dashboard.png)

## Key measures (DAX)
- Total Sales = SUMX(Sales_Data, Sales_Data[Units Sold] * Sales_Data[Price Per Unit])
- Total Quantity = SUM(Sales_Data[Units Sold])
- Transactions = COUNTROWS(Sales_Data)
- Average = AVERAGE(Sales_Data[Price Per Unit])

## Tools used
Power BI Desktop, DAX, Excel
