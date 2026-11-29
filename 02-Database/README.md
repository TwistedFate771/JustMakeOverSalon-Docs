# Database Documentation

This folder contains the database documentation for the JustMakeOverSalon System.

## Contents

The following documents and files will be organized here:

1. **Database Design** – Database structure and Entity Relationship Diagram (ERD).
2. **Database Schema** – Tables, columns, data types, primary keys, and foreign keys.
3. **Data Dictionary** – Descriptions of database tables and their fields.
4. **SQL Scripts and Migrations** – SQL scripts used to create or modify the database.
5. **Stored Procedures** – Documentation of the stored procedures used by the system.

## Purpose

This folder serves as the reference for understanding the database structure, relationships, and SQL implementation of the JustMakeOverSalon System.


## Database Design

The JustMakeOverSalon System uses `JustMakeOverSalonDB`, a SQL Server database. This diagram shows how the database links inventory replenishment requests to purchase requests, supplier quotations, purchase orders, and receiving records. Each arrow points from the table that holds the foreign key to the table it references.

### Purchasing and Receiving Relationships

```mermaid
flowchart TD
    PR["PURCHASE_REQUESTS"] -->|RepFID| REP["REPLENISHMENT_REQUESTS"]
    REP -->|ItemID| ITEM["ITEMS"]
    QUOTE["SUPPLIER_QUOTATIONS"] -->|PRID| PR
    QUOTE -->|SupplierID| SUP["SUPPLIERS"]
    PO["PURCHASE_ORDERS"] -->|PRID| PR
    PO -->|SupplierID| SUP
    MAP["PO_PR_Mapping"] -->|POID| PO
    MAP -->|PRID| PR
    DR["DELIVERY_RECEIPTS"] -->|POID| PO
    RM["RECEIVING_MEMOS"] -->|DRID| DR
```

A purchase request references a replenishment request. Supplier quotations link purchase requests to suppliers. Purchase orders reference a supplier and have a direct purchase request reference, while `PO_PR_Mapping` also records links between purchase orders and purchase requests. A delivery receipt references its purchase order, and a receiving memo references the delivery receipt.
