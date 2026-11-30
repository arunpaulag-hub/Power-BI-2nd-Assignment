# 📊 Power BI Sales Analysis

Power BI Dashboard for Sales, Customer Orders & Layoffs analysis.

## 📁 Datasets
- Amazingcart.xlsx
- Customer_Data.xlsx
- Employee_Layoffs.xlsx
- FlightData.xlsx


## 📊 Visuals
1. **Clustered Column** - Countries with Highest Orders
2. **Line Chart** - Count of Orders Per Date  
3. **Pie Chart** - Locations with Highest Layoffs (SF Bay Area ~60%)

## 🧮 DAX Used
```dax
Total_Price = Quantity * Price
Total_Sales = SUM('Customer Data'[Total Price])
Total_Rows = COUNTROWS('Customer Data')
Missing_Email_Count = COUNTBLANK('Customer Data'[Email])
Min_Price = MIN('Customer Data'[Price])
Max_Price = MAX('Customer Data'[Price])
