📊 Basic Sales Summary – SQLite + Python
📌 Task Overview

This task demonstrates how to fetch sales data from a SQLite database using Python, generate a basic sales summary, and visualize the results in a bar chart.

🛠️ Tools & Libraries Used

Python (sqlite3, pandas, matplotlib)

SQLite Database

📂 Steps Performed

Created and connected to sales_data.db SQLite database.

Created sales table with product, quantity, and price columns.

Inserted sample sales data (Coffee, Tea, Juice).

Wrote SQL query to calculate:

Total quantity sold per product

Total revenue per product

Loaded query results into Pandas DataFrame.

Visualized revenue per product using Matplotlib.

Saved chart as sales_chart.png.

📈 Final Output

Sales Summary Table:

Product	Total Qty	Revenue
Coffee	55	275.0
Juice	35	140.0
Tea	30	90.0

Bar Chart:
Displays revenue by product, highlighting Coffee as the top seller.

📚 Learning Outcome

Connecting Python with SQLite

Running SQL queries in Python

Using Pandas for data handling

Creating visualizations with Matplotlib
