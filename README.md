# 🍕 Pizza Sales Analysis — SQL Project

## 👋 Introduction

Hi, I'm **Radhey**. This is my SQL project where I analyzed a pizza restaurant's sales data to extract meaningful business insights. The goal was to understand how the business is performing — which pizzas sell the most, when customers order, what sizes they prefer, and which categories drive the most revenue.

The dataset was imported from an Excel file into **MySQL Workbench**, consisting of 4 tables — `orders`, `order_details`, `pizzas`, and `pizza_types`. I used a range of SQL techniques including joins, aggregate functions, subqueries, window functions, and time-based analysis to answer key business questions.

---

## 📊 Business Insights

### 🧾 Overall Performance
- The business received a total of **21,350 orders**, generating **$817,860.05 in revenue**.
- On average, **138 pizzas** are ordered every single day — showing strong and consistent demand.

---

### 🕐 When Do Customers Order?
- The **busiest hours are 12 PM and 1 PM**, with over 2,500 and 2,450 orders respectively — a clear lunch rush.
- A second peak happens around **5 PM to 6 PM**, indicating a dinner crowd as well.
- Orders drop sharply after 9 PM and are almost negligible before 10 AM.

---

### 🍕 What Sizes Do Customers Prefer?
- **Large pizzas** are the most ordered by quantity, making up **38%** of total sales.
- Medium and Small follow at **31.5%** and **29%** respectively.
- XL and XXL together account for barely **1%** of orders — very niche demand.
- Interestingly, **Medium size generates the highest revenue** ($249,382), suggesting it may be priced at a sweet spot.

---

### 🏆 Best Selling Pizzas
- **The Classic Deluxe Pizza** and **The Hawaiian Pizza** are the top 2 most ordered pizzas by quantity.
- When it comes to revenue, **The Thai Chicken Pizza** leads the entire menu at **$43,434**, followed closely by Barbecue Chicken and California Chicken.

---

### 📂 Category Performance
- The menu has 4 categories — **Classic, Supreme, Veggie, and Chicken**.
- Revenue is nearly evenly split across all categories (between **23% to 27%**), showing a well-balanced menu.
- **Classic** leads slightly at **26.91%** of total revenue.
- Despite Veggie having the most pizza varieties on the menu (27 items), it ranks last in revenue — suggesting lower price points or less popularity per item.
- **Chicken** category has the fewest items (18) but punches above its weight with strong per-pizza revenue.

---

## 🛠️ Tools Used
- **MySQL Workbench** — for writing and executing all SQL queries
- **Excel** — original data source, imported into MySQL

---
