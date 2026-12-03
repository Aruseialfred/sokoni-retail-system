# Sokoni Retail System: Database Analysis

## Mission Statement
The purpose of the Sokoni Retail System database is to keep accurate, organized records of products, categories, customers, orders, and staff so Sokoni can run its Nairobi retail store online.

---

## Task 1: Entities Identified From the Scenario

1. **Category** — *"Products are grouped into <u>**categories**</u>... and each <u>**category**</u> has a name and a short description."*
2. **Product** — *"The company sells a variety of <u>**products**</u>, and each <u>**product**</u> has a unique product code, a name, a description, a unit price in Kenya Shillings (KES), and a quantity currently in stock."*
3. **Customer** — *"Sokoni also keeps records of its <u>**customers**</u>."*
4. **Order** — *"Every <u>**order**</u> has a unique order number, an order date, and a status."*
5. **Staff** — *"Sokoni employs <u>**staff members**</u> who process orders."*

---

## Task 2: Attributes and Primary Keys

### 1. Category
- `category_id` **(Primary Key)**
- `name`
- `description`

### 2. Product
- `product_code` **(Primary Key)**
- `name`
- `description`
- `unit_price_kes`
- `quantity_in_stock`
- `category_id` *(Foreign Key referencing Category)*

### 3. Customer
- `customer_id` **(Primary Key)**
- `full_name`
- `email`
- `phone_number` *(format: 07XX XXX XXX)*

### 4. Order
- `order_number` **(Primary Key)**
- `order_date`
- `status` *(Pending, Shipped, Delivered)*
- `quantity_ordered`
- `customer_id` *(Foreign Key referencing Customer)*
- `product_code` *(Foreign Key referencing Product)*
- `staff_id` *(Foreign Key referencing Staff)*

### 5. Staff
- `staff_id` **(Primary Key)**
- `name`
- `role` *(Cashier, M-Pesa Reconciliation Clerk, Warehouse Attendant)*

---

## Task 3: Relationships and Cardinalities

| Relationship | Cardinality | Simple Explanation |
| :--- | :--- | :--- |
| **Category → Product** | One-to-Many (1:M) | One category contains many products; each product belongs to one category. |
| **Customer → Order** | One-to-Many (1:M) | One customer places many orders; each order is placed by one customer. |
| **Product → Order** | One-to-Many (1:M) | One product can be ordered many times; each order is for one product. |
| **Staff → Order** | One-to-Many (1:M) | One staff member processes many orders; each order is processed by one staff member. |
