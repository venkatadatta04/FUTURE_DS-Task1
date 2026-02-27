# ==========================================
# TASK 1 - Business Sales Performance Analytics
# FINAL CLEAN VERSION (No Column Errors)
# ==========================================

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import os
import random
from datetime import datetime, timedelta

# ------------------------------------------
# Step 1: Create dataset folder
# ------------------------------------------
os.makedirs("data", exist_ok=True)
file_path = "data/sales_data.csv"

# ------------------------------------------
# Step 2: Generate dataset if not exists
# ------------------------------------------
if not os.path.exists(file_path):

    np.random.seed(42)

    products = ["Laptop", "Mobile", "Tablet", "Headphones", "Camera",
                "Shoes", "Watch", "Bag", "Printer", "Monitor"]

    categories = {
        "Laptop": "Electronics",
        "Mobile": "Electronics",
        "Tablet": "Electronics",
        "Headphones": "Electronics",
        "Camera": "Electronics",
        "Shoes": "Fashion",
        "Watch": "Accessories",
        "Bag": "Fashion",
        "Printer": "Electronics",
        "Monitor": "Electronics"
    }

    regions = ["North", "South", "East", "West"]
    start_date = datetime(2024, 1, 1)

    data = []

    for i in range(1000):
        order_id = 1000 + i
        order_date = start_date + timedelta(days=random.randint(0, 364))
        product = random.choice(products)
        category = categories[product]
        region = random.choice(regions)
        quantity = random.randint(1, 5)
        price = random.randint(500, 50000)
        sales = quantity * price

        data.append([order_id, order_date, product, category, region, quantity, sales])

    df_create = pd.DataFrame(data, columns=[
        "Order_ID", "Order_Date", "Product",
        "Category", "Region", "Quantity", "Sales"
    ])

    df_create.to_csv(file_path, index=False)
    print("Dataset created successfully!")

# ------------------------------------------
# Step 3: Load Dataset
# ------------------------------------------
df = pd.read_csv(file_path)

# CLEAN COLUMN NAMES (Fix for KeyError)
df.columns = df.columns.str.strip().str.replace(" ", "_")

print("Columns in dataset:", df.columns)

# Convert date column safely
df["Order_Date"] = pd.to_datetime(df["Order_Date"], errors="coerce")

# ------------------------------------------
# KPI 1: Total Revenue
# ------------------------------------------
total_revenue = df["Sales"].sum()
print("\nTotal Revenue:", total_revenue)

# ------------------------------------------
# KPI 2: Monthly Revenue Trend
# ------------------------------------------
df["Month"] = df["Order_Date"].dt.to_period("M")
monthly_sales = df.groupby("Month")["Sales"].sum()

plt.figure()
monthly_sales.plot()
plt.title("Monthly Revenue Trend")
plt.xlabel("Month")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.show()

# ------------------------------------------
# KPI 3: Top 5 Products
# ------------------------------------------
top_products = df.groupby("Product")["Sales"].sum().sort_values(ascending=False).head(5)
print("\nTop 5 Products:\n", top_products)

plt.figure()
top_products.plot(kind="bar")
plt.title("Top 5 Products by Revenue")
plt.xlabel("Product")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.show()

# ------------------------------------------
# KPI 4: Category Performance
# ------------------------------------------
category_sales = df.groupby("Category")["Sales"].sum()
print("\nCategory Performance:\n", category_sales)

plt.figure()
category_sales.plot(kind="pie", autopct="%1.1f%%")
plt.title("Category-wise Revenue Distribution")
plt.ylabel("")
plt.show()

# ------------------------------------------
# KPI 5: Regional Performance
# ------------------------------------------
region_sales = df.groupby("Region")["Sales"].sum()
print("\nRegional Performance:\n", region_sales)

plt.figure()
region_sales.plot(kind="bar")
plt.title("Revenue by Region")
plt.xlabel("Region")
plt.ylabel("Revenue")
plt.xticks(rotation=45)
plt.show()

print("\nTask 1 Analysis Completed Successfully!")
