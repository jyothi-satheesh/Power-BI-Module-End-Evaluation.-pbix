# Power-BI-Module-End-Evaluation.-pbix
Sales Performance Analysis – Power BI

1. Project Overview

This project is developed as part of the Power BI Module End Evaluation – Intermediate Assessment.

The main objective of this project is to analyze sales data using Microsoft Power BI by performing data cleaning, data transformation, data visualization, and DAX calculations.

The project helps understand regional order distribution, top-performing products, and profit trends through interactive visualizations.

2. Dataset Information

* Dataset Name: Sales Data – Thousand Rows With Issues
* File Name: SalesData_1000Rows_WithIssues_copy.csv
* File Format: CSV
* Tool: Microsoft Power BI

Dataset Columns

The dataset contains the following columns:

* Order ID
* Order Date
* Customer
* Region
* Product
* Category
* Quantity
* Unit Price
* Sales
* Cost
* Profit

3. Tools and Technologies Used

* Microsoft Power BI Desktop
* Power Query Editor
* DAX (Data Analysis Expressions)
* CSV Dataset

4. Data Cleaning and Transformation

Data cleaning was performed using Power Query Editor.

Steps Performed

1. Imported the CSV dataset into Power BI.
2. Enabled Column Quality to identify missing and empty values.
3. Checked data quality across all columns.
4. Removed rows containing blank or null values in relevant columns.
5. Removed duplicate rows from the dataset.
6. Verified the Order Date column and its Date data type.
7. Checked column data types.
8. Applied the changes using Close & Apply.

Data Quality Check

The following columns were checked for missing values:

* Order Date
* Customer
* Region
* Product
* Unit Price
* Sales
* Cost
* Profit

The cleaned dataset was loaded into Power BI for further analysis.

5. Data Visualization

A Power BI report titled Sales Performance Analysis was created.

Three visualizations were developed:

5.1 Region-wise Order Distribution

* Visualization: Pie Chart
* Legend: Region
* Values: Count of Order ID
* Title: Region-wise Order Distribution

This visualization presents the distribution of orders across different regions.

5.2 Top 5 Products by Sales

* Visualization: Clustered Column Chart
* X-axis: Product
* Y-axis: Sum of Sales
* Visual-level filter: Top N
* Filter selection: Top 5 Products
* By Value: Sum of Sales
* Title: Top 5 Products by Sales

This visualization highlights the five products with the highest sales.

5.3 Profit Trend Over Time

* Visualization: Line Chart
* X-axis: Order Date
* Y-axis: Sum of Profit
* Title: Profit Trend Over Time

This visualization shows how profit changes over time.

6. DAX Calculations

Three DAX calculations were implemented as part of the assessment.

6.1 Calculated Table – EastRegionOrders

EastRegionOrders =
FILTER(
    'Sales Data - Thousand Rows With Issues Copy',
    'Sales Data - Thousand Rows With Issues Copy'[Region] = "East"
)

6.2 Calculated Column – ProfitCostDifference

ProfitCostDifference =
'Sales Data - Thousand Rows With Issues Copy'[Profit]
-
'Sales Data - Thousand Rows With Issues Copy'[Cost]

6.3 Measure – TotalProfit

TotalProfit =
SUM('Sales Data - Thousand Rows With Issues Copy'[Profit])

7. Report Layout

The report includes:

* Main Heading: Sales Performance Analysis
* Sales Overview
* Product Performance
* Profit Trends

The visualizations are arranged to provide a clear overview of sales performance.

8. Key Skills Demonstrated

* Data Importing
* Data Cleaning
* Handling Missing Values
* Removing Duplicate Records
* Data Type Verification
* Power Query Transformation
* Data Visualization
* Top N Filtering
* Calculated Tables
* Calculated Columns
* DAX Measures
* Sales Performance Analysis

9. Conclusion

This project demonstrates the practical application of Microsoft Power BI for sales data analysis.

Through data cleaning, transformation, visualization, and DAX calculations, the project converts raw sales data into a structured report that helps understand regional order distribution, product performance, and profit trends.

⸻

Assessment: Intermediate Assessment
Module: Power BI Module End Evaluation
Project: Sales Performance Analysis
Technology: Microsoft Power BI
