# 🍽️ Restaurant Menu & Order Management System (Python)

## 📌 Overview

This project simulates a **Restaurant Order Management System** using core Python data structures such as **lists, dictionaries, and nested combinations**.

The system handles:

* Menu exploration
* Cart operations
* Inventory tracking
* Sales analytics

It mimics real-world backend logic used in food delivery platforms and POS systems.

---

## 🎯 Key Learning Outcomes

* Working with nested dictionaries and lists
* Designing reusable functions for modular code
* Implementing validation and error handling
* Performing aggregation and analytics (similar to SQL)
* Managing state (cart, inventory, sales logs)
* Applying deep copy to protect original data

---

# 🧩 Task 1 — Menu Exploration

### 🔍 Objective

Explore and analyze a restaurant menu stored as a nested dictionary.

### ⚙️ Features Implemented

* Grouped menu items by category (Starters, Mains, Desserts)
* Displayed formatted menu with availability status
* Computed:

  * Total items
  * Available items
  * Most expensive item
  * Items priced under ₹150

### 💡 Key Concept

Used `set()` to extract unique categories and nested loops for grouping.

---

# 🛒 Task 2 — Cart Operations

### 🔍 Objective

Simulate a customer ordering system with dynamic cart management.

### ⚙️ Features Implemented

#### ✔ Add to Cart

* Validates:

  * Item exists in menu
  * Item is available
* Prevents duplicate entries by updating quantity

#### ✔ Remove from Cart

* Removes item by name
* Handles non-existent items gracefully

#### ✔ Update Quantity

* Updates quantity of existing items

#### ✔ Order Summary

* Calculates:

  * Subtotal
  * GST (5%)
  * Final payable amount

### 💡 Key Enhancements

* Used modular functions (`add_to_cart`, `remove_from_cart`, etc.)
* Implemented clean formatting for billing output
* Prevented duplicate cart entries (important real-world logic)

---

# 📦 Task 3 — Inventory Tracker

### 🔍 Objective

Manage stock levels and ensure safe data manipulation.

### ⚙️ Features Implemented

#### ✔ Deep Copy Protection

* Used:

```python id="d8c7qg"
import copy
inventory_backup = copy.deepcopy(inventory)
```

* Demonstrated that modifying original inventory does not affect backup

#### ✔ Order Fulfilment

* Deducted stock based on cart quantities
* Prevented negative stock values

#### ✔ Reorder Alerts

* Triggered alerts when stock ≤ reorder level

### 💡 Key Insight

Deep copy ensures **data integrity**, a critical concept in production systems.

---

# 📊 Task 4 — Sales Log Analysis

### 🔍 Objective

Analyze sales data stored across multiple dates.

### ⚙️ Features Implemented

#### ✔ Revenue Analysis

* Calculated total revenue per day
* Identified best-selling day

#### ✔ Item Popularity

* Counted frequency of items across all orders
* Identified most ordered item

#### ✔ Dynamic Data Update

* Added new day (`2025-01-05`)
* Recomputed all metrics to reflect updated data

#### ✔ Enumerated Order Listing

* Flattened nested data structure
* Used `enumerate()` to generate a numbered list of all orders

### 💡 Key Insight

This task mirrors SQL operations like:

* `GROUP BY`
* `COUNT`
* `MAX`

---
# 🧠 Real-World Relevance

This system reflects real backend workflows used in:

* Food delivery apps (Zomato, Swiggy)
* E-commerce carts
* POS (Point of Sale) systems
* Inventory management platforms

---

# 👩‍💻 Author

**Ekta Tiwari**

---

## 🌟 Final Note

This project demonstrates how core Python data structures can be used to build scalable, real-world systems involving data processing, validation, and analytics.
