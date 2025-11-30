🍽️ Zomato MySQL Project

A simple and clean Zomato-style food ordering system built using MySQL, Python (Flask), HTML/CSS, and Jupyter Notebook.
This project handles menu items, categories, customers, orders, order items, and payments — complete with SQL queries and analytics.

🌟 Features
🔹 Backend (MySQL)

Tables for:

category

items

customers

orders

order_items

payments

Foreign key relationships

Clean, normalized database structure

Insert, update, delete operations

Analytical SQL queries for:

Total revenue

Daily revenue

Best-selling items

Category-wise performance

🔹 Frontend

Basic HTML interface to display menu items

“Add to Cart” functionality

Delivery address input

“Place Order” button

🔹 Flask App

Connects HTML frontend to MySQL backend

Handles:

Adding items to cart

Placing orders

Storing customer info

Inserting items into orders + order_items

Displays alerts for errors like:

Invalid items

Missing data

Incorrect DB credentials

🗂️ Project Structure
.
├── app_index.py          # Flask backend
├── templates/
│   └── index.html        # Frontend UI
├── zomato.ipynb          # Jupyter notebook with SQL queries
├── .gitignore            # Virtual environment ignored
└── venv/ (ignored)       # Python virtual environment

🛢️ Database Schema (MySQL)
1️⃣ category
column	type
category_id	INT (PK)
category_name	VARCHAR(255)
2️⃣ items
column	type
item_id	INT (PK)
item_name	VARCHAR(255)
price	DECIMAL
category_id	INT (FK)
3️⃣ customers
column	type
customer_id	INT (PK)
name	VARCHAR(255)
phone	VARCHAR(255)
email	VARCHAR(255)
4️⃣ orders
column	type
order_id	INT (PK)
customer_id	INT (FK)
order_date	TIMESTAMP
5️⃣ order_items
column	type
order_id	INT (FK)
item_id	INT (FK)
quantity	INT
price	DECIMAL
6️⃣ payments
column	type
payment_id	INT (PK)
order_id	INT (FK)
amount	DECIMAL
status	VARCHAR(50)
📊 Sample SQL Analytics
⭐ Total Revenue
SELECT SUM(price * quantity) AS total_revenue
FROM order_items;

⭐ Daily Revenue
SELECT DATE(order_date) AS date,
       SUM(oi.quantity * i.price) AS daily_revenue
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
JOIN items i ON oi.item_id = i.item_id
GROUP BY DATE(order_date)
ORDER BY date;

⭐ Best-Selling Items
SELECT i.item_name, SUM(oi.quantity) AS total_sold
FROM order_items oi
JOIN items i ON oi.item_id = i.item_id
GROUP BY i.item_name
ORDER BY total_sold DESC;

🚀 How to Run the Project
1. Install dependencies
pip install flask mysql-connector-python

2. Start Flask server
python app_index.py

3. Open in browser
http://127.0.0.1:5000/

💛 Author

Made with ✨ love + SQL ✨
by U.Ahanamol
