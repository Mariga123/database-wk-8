# E-commerce Store Database Management System

## 🏗️ Database Schema
### Main Entities:
1. **Customers** → Stores customer information.  
2. **Addresses** → Each customer can have multiple addresses (One-to-Many).  
3. **Suppliers** → Companies supplying products.  
4. **Products** → Store product details with price, SKU, and availability.  
5. **Categories** → Products grouped into categories.  
6. **Orders** → Customer purchase records.  
7. **OrderItems** → Products included in each order.  
8. **Payments** → Payment transactions for orders.  
9. **Reviews** → Customers review products.  
10. **Roles & UserRoles** → Simple role-based access control (RBAC).  

## ⚙️ Setup Instructions
1. Install **MySQL** (or use MySQL Workbench).  
2. Clone or download this project.  
3. Open **`ecommerce_schema.sql`** in MySQL Workbench or run in terminal:  
   ```bash
   mysql -u root -p < ecommerce_schema.sql
   ```
4. Verify the database was created:  
   ```sql
   SHOW DATABASES;
   USE ecommerce_store;
   SHOW TABLES;
   ```

---

## 🧪 Testing the Database
Try running queries such as:
```sql
-- List all customers
SELECT * FROM customers;

-- Show all products and their categories
SELECT p.name, c.name AS category
FROM products p
JOIN product_categories pc ON p.product_id = pc.product_id
JOIN categories c ON pc.category_id = c.category_id;

-- Show all orders with customer names and totals
SELECT o.order_id, c.first_name, c.last_name, o.total
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id;
```
---

✍️ Author: *JOHN MARIGA*  
📅 Date: *2025*  
