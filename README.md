Customer Behavior Analysis

An end-to-end data analysis project on 3,900 retail purchases: cleaning in Python, analysis in SQL Server, and an interactive dashboard in Power BI.

Customer Behavior Dashboard

Tools
Python (pandas): data cleaning and feature engineering
SQL Server: storage and business questions
Power BI: interactive dashboard
SQLAlchemy and pyodbc: loading the clean data from Python into SQL Server
Dataset

customer_shopping_behavior.csv has 3,900 rows and 18 columns. It covers customer details (age, gender, location), the purchase (item, category, amount, size, color, season), and behavior (review rating, subscription, shipping type, discount, previous purchases, payment method, purchase frequency).

Process
1. Cleaning in Python (customer_behavior.ipynb)
Checked structure, data types and summary statistics.
Filled 37 missing review ratings with the median rating of each product category.
Standardized column names to lowercase snake_case and renamed Purchase Amount (USD) to purchase_amount.
Created age_group by splitting age into four equal groups: Young Adult, Adult, Middle-aged, Senior.
Created purchase_frequency_days by mapping purchase frequency labels (Weekly, Monthly, Annually and so on) to days.
Dropped promo_code_used, because it matched discount_applied on every row.
Loaded the clean table into a SQL Server database (customer_behavior).
2. Analysis in SQL (customer_behavior.sql)

Ten business questions, using aggregation, CTEs, window functions and CASE logic:

Total revenue by gender
Customers who used a discount but still spent above the average
Top 5 products by average review rating
Average purchase amount: Standard vs Express shipping
Do subscribers spend more? Average spend and total revenue by subscription status
Top 5 products by share of purchases with a discount
Customer segments (New, Returning, Loyal) by previous purchases
Top 3 products in each category
Are repeat buyers (more than 5 previous purchases) more likely to subscribe?
Revenue contribution by age group
3. Dashboard in Power BI
KPI cards: number of customers, average purchase amount, average review rating
Customers by subscription (donut)
Revenue and number of purchases by category
Revenue and number of purchases by age group
Slicers for subscription status, gender, category and shipping type
Context lines built with DAX measures, so they update with every filter
Key insights
Clothing leads: 45% of revenue ($104.3K) and 1,737 of 3,900 purchases. Outerwear brings in under 8%.
Subscribers don't spend more: 27% of customers subscribe, with an average order of $59.49 against $59.87 for non-subscribers.
Age barely matters: Young Adults spend the most ($62.1K), but every age group sits between 24% and 27% of revenue.
Male customers account for 68% of revenue ($157.9K against $75.2K).
Ratings are flat: every category averages 3.7 to 3.8 out of 5.
Recommendations
Rethink the subscription offer, since subscribers currently spend no more per order than other customers.
Protect and grow Clothing, the largest revenue driver, and review the range and pricing in Outerwear.
Test campaigns aimed at female customers, who bring in about a third of revenue.
Repository files
File	Description
Business Problem Document.pdf	The business problem and the questions this project answers
Customer Shopping Behavior Analysis.pdf	Project report
customer_shopping_behavior.csv	Raw dataset
customer_behavior.ipynb	Python cleaning and loading to SQL Server
customer_behavior.sql	SQL business questions
Customer_behavior.pbix	Power BI dashboard
Dashboard.png	Dashboard screenshot
How to run it
Install Python with pandas, SQLAlchemy and pyodbc, and have SQL Server running.
Open customer_behavior.ipynb, update the server name in the connection string, and run all cells. This cleans the CSV and loads it into the customer_behavior database.
Run customer_behavior.sql in SQL Server Management Studio to answer the 10 business questions.
Open Customer_behavior.pbix in Power BI Desktop. If asked, point the data source to your own SQL Server.
Author

Sukhneek Singh
