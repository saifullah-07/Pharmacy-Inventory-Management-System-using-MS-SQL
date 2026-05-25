# Pharmacy Inventory Management System

## Project Overview
The Pharmacy Inventory Management System is a SQL Server-based database project developed to manage pharmaceutical inventory, supplier records, medicine purchases, sales transactions, and customer invoices efficiently.

This system automates inventory updates, sales processing, and reporting operations while maintaining data consistency through triggers, stored procedures, and relational constraints.

---

## Features

### Inventory Management
- Add and manage medicines
- Track stock quantities
- Monitor expiry dates
- Manage rack locations
- Categorize medications

### Supplier Management
- Store supplier details
- Track supplier-company relationships
- Maintain supplier contact information

### Purchase Management
- Record medicine purchases
- Automatically update inventory using triggers
- Maintain manufacturing and expiry records

### Sales Management
- Process customer sales
- Generate invoices
- Apply discounts
- Automatically reduce stock quantities

### Reporting
- Daily sales reports
- Current inventory reports
- Expiry monitoring
- Customer purchase history
- Total sales analytics

### Database Features
- Stored Procedures
- Triggers
- Table-Valued Functions
- Views
- Indexing
- Transaction Handling
- Error Handling

---

## Technologies Used

- Microsoft SQL Server
- T-SQL (Transact-SQL)

---

## Database Tables

| Table Name | Description |
|------------|-------------|
| Supplier | Stores supplier information |
| Medication | Stores medicine inventory |
| Purchase | Stores purchase transactions |
| Staff | Stores pharmacy staff records |
| Customer | Stores customer details |
| Sales | Stores sales transactions |
| Customer_Invoice | Stores invoice details |

---

## Database Relationships

- One Supplier can supply many Medications
- One Customer can have many Sales
- One Sale can contain many Invoice Records
- One Medication can appear in multiple Invoice Records

---

## Trigger

### trg_AfterPurchase
Automatically:
- Adds new medications to inventory
- Updates stock quantities
- Updates expiry dates
- Updates unit prices after purchases

---

## Stored Procedures

### sp_ProcessSale
Processes medicine sales by:
- Creating customer records
- Validating stock availability
- Applying discounts
- Generating invoices
- Updating inventory stock

### GetTotalSales
Generates sales analytics between two dates:
- Total sales
- Average sales
- Total discounts
- Revenue analysis

---

## Function

### dbo.GetMedicationSupplierInfo
Returns detailed supplier and medication information for a specific medicine.

---

## Views

### vw_InventoryStatus
Displays:
- Inventory status
- Expiry alerts
- Stock alerts
- Supplier information

### vw_SalesSummary
Displays:
- Monthly sales summary
- Total discounts
- Units sold

---

## Indexing

Indexes are implemented on:
- Supplier names
- Medication names
- Categories
- Sales dates
- Invoice references
- Expiry dates

These indexes improve query performance and database efficiency.

---

## Sample Functionalities

### Check Expiring Medicines
```sql
SELECT * 
FROM vw_InventoryStatus
WHERE status = 'Expiring Soon';
