# 🍕 Pizza Sales Data Analysis (SQL)

## 📌 Project Overview

This project focuses on analysing pizza sales data using **MySQL** and
**Microsoft Excel**.

The objective is to explore sales performance, customer ordering
patterns, popular pizza types, revenue contribution, and sales trends to
generate meaningful business insights.

This is a learning and portfolio project based on a publicly available
tutorial dataset.

## 🎯 Business Objectives

-   Analyse total orders and revenue.
-   Identify the best-performing pizza types.
-   Understand sales performance by pizza size and category.
-   Analyse ordering patterns by date and hour.
-   Calculate revenue contribution by pizza category.
-   Examine cumulative revenue trends.
-   Generate insights to support business decisions.

## 🛠️ Tools & Technologies

-   **MySQL 8.0+** -- SQL analysis
-   **MySQL Workbench** -- Query execution
-   **Microsoft Excel** -- Dashboard and visualization
-   **CSV Files** -- Dataset

## 📂 Dataset Description

  -----------------------------------------------------------------------
  File Name                           Description
  ----------------------------------- -----------------------------------
  `orders.csv`                        Order IDs, order dates, and order
                                      times

  `orders_details.csv`                Order detail IDs, order IDs, pizza
                                      IDs, and quantities

  `pizzas.csv`                        Pizza IDs, pizza type IDs, sizes,
                                      and prices

  `pizza_types.csv`                   Pizza type names, categories, and
                                      ingredients
  -----------------------------------------------------------------------

## 📊 SQL Analysis

The project includes 13 business questions divided into three levels.

### Basic Analysis

1.  Retrieve the total number of orders placed.
2.  Calculate the total revenue generated from pizza sales.
3.  Identify the highest-priced pizza.
4.  Identify the most common pizza size ordered.
5.  List the top 5 most ordered pizza types along with their quantities.

### Intermediate Analysis

6.  Find the total quantity of each pizza category ordered.
7.  Determine the distribution of orders by hour of the day.
8.  Find the category-wise distribution of pizzas.
9.  Calculate the average number of pizzas ordered per day.
10. Determine the top 3 pizza types based on revenue.

### Advanced Analysis

11. Calculate the percentage contribution of each pizza type to total
    revenue.
12. Analyse the cumulative revenue generated over time.
13. Determine the top 3 revenue-generating pizza types within each pizza
    category.

## 📈 Excel Dashboard

The Excel dashboard contains 10 worksheets:

-   Dashboard
-   Monthly Trends
-   Category Analysis
-   Top Pizzas
-   Hourly Orders
-   Size Analysis
-   Raw Orders
-   Raw Order Details
-   Raw Pizza Types
-   Raw Pizzas

The dashboard presents key performance indicators and visualizations to
help understand pizza sales performance.

## 📁 Repository Structure

``` text
Pizza-Sales-SQL-Analysis/
│
├── Pizza_Sales_Analysis.sql
├── Pizza_Sales_Dashboard.xlsx
├── Questions.txt
├── README.md
├── orders_details.csv
├── orders.csv
├── pizza_types.csv
└── pizzas.csv
```

## ▶️ How to Run the Project

1.  Install MySQL 8.0 or later.
2.  Open MySQL Workbench.
3.  Create a new database for the project.
4.  Import all four CSV files into MySQL.
5.  Use the following table names:
    -   `orders`
    -   `orders_details`
    -   `pizzas`
    -   `pizza_types`
6.  Open `Pizza_Sales_Analysis.sql`.
7.  Select your project database and execute the SQL queries.
8.  Open `Pizza_Sales_Dashboard.xlsx` to explore the dashboard.

**Important:** Ensure that the imported table names and column names
match the SQL script. The `orders` table contains the columns `date` and
`time`.

## 📌 Notes & Limitations

-   Revenue is calculated using pizza quantity multiplied by the listed
    pizza price.
-   The analysis does not account for taxes, discounts, delivery
    charges, or refunds.
-   The results represent the historical dataset and may not reflect
    current business performance.
-   This project is intended for learning, SQL practice, and portfolio
    demonstration.

## 👨‍💻 Author

Created as a SQL Data Analysis Portfolio Project.
