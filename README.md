# ✅ Task 8: Stored Procedures & Functions in SQL (Northwind)

This task demonstrates the creation of **Stored Procedures** and **User-Defined Functions (UDFs)** using **MySQL syntax**.  
It also explains how to handle similar functionality in **SQLite**, which does not natively support stored routines.

---

## 📂 Project Structure
📁 SQL-Task8/
├── task8.sql # MySQL stored procedures and functions
├── README.md # Explanation and examples


---

## 📝 What are Stored Procedures and Functions?

- **Stored Procedure:** A reusable block of SQL code that can accept parameters and return result sets.
- **Function:** Similar to a procedure but returns a single value and can be used inside queries.

---

### ✅ Example: Stored Procedure
```sql
CREATE PROCEDURE GetCustomerOrders(IN custID VARCHAR(10))
BEGIN
    SELECT OrderID, OrderDate, ShipCountry
    FROM Orders
    WHERE CustomerID = custID;
END;
