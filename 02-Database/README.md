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


## Database Schema

### `dbo.PURCHASE_REQUESTS`

Stores purchase requests created from inventory replenishment requests.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `PRID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `RepFID` | `int` | No | Unique foreign key to `dbo.REPLENISHMENT_REQUESTS.RepFID`. Each replenishment request can have at most one purchase request. |
| `CreatedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID`. |
| `DateCreated` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |
| `Status` | `varchar(30)` | No | Defaults to `Open`. A check constraint limits the allowed values. |

`dbo.PO_PR_Mapping`, `dbo.PURCHASE_ORDERS`, and `dbo.SUPPLIER_QUOTATIONS` reference this table through `PRID`.



### `dbo.REPLENISHMENT_REQUESTS`

Tracks items that need replenishment, how much stock has been received, and the originating requisition when one exists.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RepFID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID`. |
| `QuantityNeeded` | `int` | No | A check constraint requires a value greater than `0`. |
| `DateGenerated` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |
| `Status` | `varchar(30)` | No | Defaults to `Pending`. A check constraint limits the allowed values. |
| `QuantityReceived` | `int` | No | Defaults to `0`. |
| `OriginRequisitionID` | `int` | Yes | Optional foreign key to `dbo.REQUISITIONS.RequisitionID`. |

`dbo.PURCHASE_REQUESTS.RepFID` references this table.


### `dbo.SUPPLIER_QUOTATIONS`

Stores the prices suppliers quote for purchase requests and records whether a quotation is recommended.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `QuotationID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `PRID` | `int` | No | Foreign key to `dbo.PURCHASE_REQUESTS.PRID`. |
| `SupplierID` | `int` | No | Foreign key to `dbo.SUPPLIERS.SupplierID`. |
| `QuotedPrice` | `decimal(10,2)` | No | A check constraint requires a value greater than or equal to `0`. |
| `IsRecommended` | `bit` | No | Defaults to `0`. A value of `1` marks the quotation as recommended. |
| `DateQuoted` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |

The combination of `PRID` and `SupplierID` is unique, so each supplier can have at most one quotation per purchase request.


### `dbo.PURCHASE_ORDERS`

Stores supplier purchase orders, including the associated purchase request, approval information, quantity, pricing, and order status.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `POID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `PRID` | `int` | No | Foreign key to `dbo.PURCHASE_REQUESTS.PRID`. |
| `SupplierID` | `int` | No | Foreign key to `dbo.SUPPLIERS.SupplierID`. |
| `ApprovedByUserID` | `int` | Yes | Optional foreign key to `dbo.USERS.UserID`. |
| `QuantityOrdered` | `int` | No | Must be greater than `0`. |
| `UnitPrice` | `decimal(10,2)` | No | Must be greater than or equal to `0`. |
| `TotalAmount` | `decimal(12,2)` | No | Must be nonnegative and equal `QuantityOrdered × UnitPrice`. |
| `Status` | `varchar(30)` | No | Defaults to `Pending Approval`. A check constraint limits the allowed values. |
| `DateIssued` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |

`dbo.DELIVERY_RECEIPTS`, `dbo.EMAIL_LOGS`, `dbo.PO_PR_Mapping`, `dbo.PURCHASING_DR_TRACKING`, `dbo.PURCHASING_FOLLOWUPS`, and `dbo.PURCHASING_PO_TRACKING` reference this table.




### `dbo.DELIVERY_RECEIPTS`

Records supplier deliveries against purchase orders, including the delivery date, status, and any notes.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `DRID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `POID` | `int` | No | Foreign key to `dbo.PURCHASE_ORDERS.POID`. |
| `DeliveryDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |
| `Status` | `varchar(30)` | No | Defaults to `Accepted`. A check constraint limits the allowed values. |
| `Notes` | `nvarchar(max)` | Yes | Optional notes about the delivery. |

`dbo.DELIVERY_RECEIPT_DETAILS`, `dbo.PURCHASING_DR_TRACKING`, and `dbo.RECEIVING_MEMOS` reference this table.


### `dbo.DELIVERY_RECEIPT_DETAILS`

Stores the items on each supplier delivery receipt and records how many units were delivered, accepted, or rejected.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `DRDetailID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `DRID` | `int` | No | Foreign key to `dbo.DELIVERY_RECEIPTS.DRID`. |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID`. |
| `QuantityDelivered` | `int` | No | Must be greater than `0`. |
| `QuantityAccepted` | `int` | No | Defaults to `0`. |
| `QuantityRejected` | `int` | No | Defaults to `0`. |
| `Remarks` | `nvarchar(500)` | Yes | Optional notes about this item on the delivery receipt. |

The combination of `DRID` and `ItemID` is unique, so an item can appear at most once per delivery receipt. The table-level check constraint `CK_DRDETAILS_Quantities` validates the quantity fields.


### `dbo.RECEIVING_MEMOS`

Records who received a supplier delivery, when it was received, and whether inventory was updated.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RMID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `DRID` | `int` | No | Unique foreign key to `dbo.DELIVERY_RECEIPTS.DRID`. Each delivery receipt can have at most one receiving memo. |
| `ReceivedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID`. Identifies the user who received the delivery. |
| `DateReceived` | `datetime2(0)` | No | Defaults to `SYSDATETIME()`. |
| `Remarks` | `nvarchar(max)` | Yes | Optional notes about the receipt. |
| `InventoryUpdated` | `bit` | No | Defaults to `0`. A value of `1` indicates inventory was updated. |

`dbo.RECEIVING_MEMO_DETAILS.RMID` references this table.



### `dbo.RECEIVING_MEMO_DETAILS`

Records each item received under a receiving memo and the quantity received.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RMDetailID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `RMID` | `int` | No | Foreign key to `dbo.RECEIVING_MEMOS.RMID`. |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID`. |
| `QuantityReceived` | `int` | No | The check constraint `CK_RMDETAILS_Quantity` requires a value greater than `0`. |

The combination of `RMID` and `ItemID` is unique, so each item can appear at most once per receiving memo.


### `dbo.PO_PR_Mapping`

Links purchase orders to purchase requests. Each row represents one order–request pair.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `POID` | `int` | No | Part of the composite primary key. Foreign key to `dbo.PURCHASE_ORDERS.POID`. |
| `PRID` | `int` | No | Part of the composite primary key. Foreign key to `dbo.PURCHASE_REQUESTS.PRID`. |

The primary key is the combination of `POID` and `PRID`. This prevents duplicate links between the same purchase order and purchase request.



### `dbo.SUPPLIERS`

Stores supplier codes, names, contact details, and active status for use in purchasing.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `SupplierID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `SupplierCode` | `varchar(30)` | No | Unique supplier code. |
| `SupplierName` | `nvarchar(100)` | No | Supplier name. |
| `ContactPersonLastName` | `nvarchar(50)` | No | Contact person's last name. |
| `ContactPersonFirstName` | `nvarchar(50)` | No | Contact person's first name. |
| `ContactPersonMiddleName` | `nvarchar(50)` | Yes | Optional middle name. |
| `Phone` | `varchar(20)` | No | Supplier phone number. |
| `Email` | `nvarchar(254)` | Yes | Optional email address. Covered by the unique index `UX_SUPPLIERS_Email`. |
| `Address` | `nvarchar(1000)` | Yes | Optional supplier address. |
| `IsActive` | `bit` | No | Defaults to `1`, which marks the supplier as active. |

`dbo.PURCHASE_ORDERS.SupplierID` and `dbo.SUPPLIER_QUOTATIONS.SupplierID` reference this table.



### `dbo.ITEMS`

Stores the item catalog, including each item's code, category, unit of measure, reorder point, unit price, and active status.

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `ItemID` | `int` | No | Primary key. SQL Server generates IDs starting at `1` and incrementing by `1`. |
| `ItemCode` | `varchar(30)` | No | Unique item code. |
| `ItemName` | `nvarchar(100)` | No | Item name. |
| `CategoryID` | `int` | No | Foreign key to `dbo.CATEGORIES.CategoryID`. |
| `UnitOfMeasure` | `nvarchar(20)` | No | Unit used to count the item, such as bottle or tube. |
| `ReorderPoint` | `int` | No | Defaults to `10`. A check constraint requires a value greater than or equal to `0`. |
| `UnitPrice` | `decimal(10,2)` | No | A check constraint requires a value greater than or equal to `0`. |
| `IsActive` | `bit` | No | Defaults to `1`, which marks the item as active. |

`ItemID` is referenced by `dbo.ACKNOWLEDGEMENT_RECEIPT_DETAILS`, `dbo.DELIVERY_ITEMS`, `dbo.DELIVERY_RECEIPT_DETAILS`, `dbo.INVENTORY`, `dbo.INVENTORY_LOGS`, `dbo.RECEIVING_MEMO_DETAILS`, `dbo.REPLENISHMENT_REQUESTS`, and `dbo.REQUISITION_DETAILS`.
