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




### `dbo.ACKNOWLEDGEMENT_RECEIPT_DETAILS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `ARDetailID` | `int` | No | Primary key `PK_AR_DETAILS`. `IDENTITY(1,1)` |
| `ARID` | `int` | No | Part of unique key `UQ_ARDETAILS_AR_Item`. Foreign key to `dbo.ACKNOWLEDGEMENT_RECEIPTS.ARID` |
| `ItemID` | `int` | No | Part of unique key `UQ_ARDETAILS_AR_Item`. Foreign key to `dbo.ITEMS.ItemID` |
| `QuantityIssued` | `int` | No | Must be greater than `0` |

### `dbo.ACKNOWLEDGEMENT_RECEIPTS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `ARID` | `int` | No | Primary key `PK_ACKNOWLEDGEMENT_RECEIPTS`. `IDENTITY(1,1)` |
| `RequisitionID` | `int` | No | Foreign key to `dbo.REQUISITIONS.RequisitionID` |
| `IssuedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `ReceivedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `IssueDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `ESignatureData` | `nvarchar(max)` | No | — |
| `Status` | `varchar(30)` | No | Defaults to `Fulfilled`. Allowed values are `Cancelled`, `With Discrepancies`, `Fulfilled`, and `Pending`. |

### `dbo.CATEGORIES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `CategoryID` | `int` | No | Primary key `PK_CATEGORIES`. `IDENTITY(1,1)` |
| `CategoryName` | `nvarchar(50)` | No | Unique key `UQ_CATEGORIES_CategoryName` |
| `IsActive` | `bit` | No | Defaults to `1` |

### `dbo.DELIVERIES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `DeliveryID` | `int` | No | Primary key `PK_DELIVERIES`. `IDENTITY(1,1)` |
| `ARCode` | `varchar(30)` | No | Unique key `UQ_DELIVERIES_ARCode` |
| `RequisitionID` | `int` | No | Foreign key to `dbo.REQUISITIONS.RequisitionID` |
| `RequestorUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `GeneratedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `GeneratedDate` | `datetime2(7)` | No | Defaults to `SYSDATETIME()` |
| `IssuedDate` | `datetime2(7)` | Yes | — |
| `DiscrepancyNotes` | `nvarchar(1000)` | Yes | — |
| `SignedByUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `SignedDate` | `datetime2(7)` | Yes | — |
| `Status` | `varchar(30)` | No | Allowed values are `Generated`, `Issued`, and `Completed`. |
| `ESignatureData` | `nvarchar(max)` | Yes | — |
| `DiscrepancyResolvedAt` | `datetime` | Yes | — |
| `CorrectedAt` | `datetime` | Yes | — |
| `CorrectedByUserID` | `int` | Yes | — |
| `CorrectionNotes` | `nvarchar(500)` | Yes | — |
| `IssuedByUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `IssuedSignatureData` | `nvarchar(max)` | Yes | — |

### `dbo.DELIVERY_ITEMS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `DeliveryItemID` | `int` | No | Primary key `PK_DELIVERY_ITEMS`. `IDENTITY(1,1)` |
| `DeliveryID` | `int` | No | Foreign key to `dbo.DELIVERIES.DeliveryID` |
| `RequisitionDetailID` | `int` | No | Foreign key to `dbo.REQUISITION_DETAILS.RequisitionDetailID` |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID` |
| `Quantity` | `int` | No | Must be greater than `0` |

### `dbo.DELIVERY_SIGNATURE_HISTORY`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `SignatureHistoryID` | `int` | No | Primary key `PK_DELIVERY_SIGNATURE_HISTORY`. `IDENTITY(1,1)` |
| `DeliveryID` | `int` | No | Foreign key to `dbo.DELIVERIES.DeliveryID` |
| `Stage` | `varchar(20)` | No | Allowed values are `Received` and `Issued`. |
| `UserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `SignatureData` | `nvarchar(max)` | No | — |
| `SignedAt` | `datetime2(7)` | No | Defaults to `SYSDATETIME()` |

### `dbo.DOCUMENT_SIGNATURE_STAGES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `StageID` | `int` | No | Primary key `PK_DOCUMENT_SIGNATURE_STAGES`. `IDENTITY(1,1)` |
| `DocumentType` | `varchar(40)` | No | — |
| `Stage` | `varchar(40)` | No | — |
| `StageLabel` | `nvarchar(80)` | No | — |
| `RoleLabel` | `nvarchar(80)` | No | — |
| `PermissionCodes` | `varchar(200)` | No | — |
| `SortOrder` | `int` | No | Defaults to `0` |
| `IsActive` | `bit` | No | Defaults to `1` |

### `dbo.DOCUMENT_SIGNATURES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `SignatureID` | `bigint` | No | Primary key `PK_DOCUMENT_SIGNATURES`. `IDENTITY(1,1)` |
| `DocumentType` | `varchar(40)` | No | — |
| `DocumentID` | `int` | No | — |
| `Stage` | `varchar(40)` | No | — |
| `SignerUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `SignerName` | `nvarchar(200)` | No | — |
| `SignerRole` | `nvarchar(100)` | No | — |
| `SignatureImage` | `nvarchar(max)` | No | — |
| `DocumentHash` | `char(64)` | No | — |
| `ConfirmationAccepted` | `bit` | No | Defaults to `1` |
| `SignedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `IsActive` | `bit` | No | Defaults to `1` |
| `RevokedAt` | `datetime2(0)` | Yes | — |
| `RevokedByUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `RevokeReason` | `nvarchar(500)` | Yes | — |

### `dbo.EMAIL_LOGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `EmailLogID` | `bigint` | No | Primary key `PK_EMAIL_LOGS`. `IDENTITY(1,1)` |
| `POID` | `int` | No | Foreign key to `dbo.PURCHASE_ORDERS.POID` |
| `EmailType` | `varchar(30)` | No | Defaults to `PURCHASE_ORDER` |
| `FollowupID` | `int` | Yes | — |
| `RecipientEmail` | `nvarchar(255)` | No | — |
| `Subject` | `nvarchar(300)` | No | — |
| `EmailStatus` | `varchar(20)` | No | Defaults to `Pending`. Allowed values are `Pending`, `Sent`, and `Failed`. |
| `SentAt` | `datetime2(0)` | Yes | — |
| `ErrorMessage` | `nvarchar(1000)` | Yes | — |
| `TriggeredByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `CreatedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.EMAIL_SETTINGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `SettingID` | `tinyint` | No | Primary key `PK_EMAIL_SETTINGS`. Defaults to `1` and must equal `1`. |
| `SenderEmail` | `nvarchar(255)` | No | Defaults to an empty string |
| `SenderName` | `nvarchar(120)` | No | Defaults to `Just MakeOver Beauty Salon & Spa` |
| `EncryptedAppPassword` | `nvarchar(max)` | Yes | — |
| `SmtpHost` | `nvarchar(150)` | No | Defaults to `smtp.gmail.com` |
| `SmtpPort` | `int` | No | Defaults to `587`. Must be between `1` and `65535`, inclusive. |
| `UseStartTls` | `bit` | No | Defaults to `1` |
| `UpdatedByUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `UpdatedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.INVENTORY`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `InventoryID` | `int` | No | Primary key `PK_INVENTORY`. `IDENTITY(1,1)` |
| `ItemID` | `int` | No | Unique key `UQ_INVENTORY_ItemID`. Foreign key to `dbo.ITEMS.ItemID` |
| `QuantityOnHand` | `int` | No | Defaults to `0`. Must be nonnegative. |
| `QuantityReserved` | `int` | No | Defaults to `0`. Must be nonnegative and cannot exceed `QuantityOnHand`. |
| `LastUpdated` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.INVENTORY_LOGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `InventoryLogID` | `bigint` | No | Primary key `PK_INVENTORY_LOGS`. `IDENTITY(1,1)` |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID` |
| `UserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `TransactionType` | `varchar(30)` | No | Allowed values are `Adjustment`, `Release`, `Reservation`, `Stock Out`, and `Stock In`. |
| `QuantityChange` | `int` | No | — |
| `PreviousQuantity` | `int` | No | Must be nonnegative |
| `NewQuantity` | `int` | No | Must be nonnegative and equal `PreviousQuantity + QuantityChange`. |
| `ReferenceType` | `varchar(30)` | Yes | — |
| `ReferenceID` | `int` | Yes | — |
| `Remarks` | `nvarchar(500)` | Yes | — |
| `TransactionDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.INVENTORY_RESERVATIONS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `ReservationID` | `int` | No | Primary key `PK_INVENTORY_RESERVATIONS`. `IDENTITY(1,1)` |
| `RequisitionDetailID` | `int` | No | Foreign key to `dbo.REQUISITION_DETAILS.RequisitionDetailID` |
| `QuantityReserved` | `int` | No | Must be greater than `0` |
| `ReservationDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `Status` | `varchar(30)` | No | Defaults to `Active`. Allowed values are `Active`, `Fulfilled`, `Cancelled`, and `Released`. |

### `dbo.NOTIFICATIONS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `NotificationID` | `bigint` | No | Primary key `PK_NOTIFICATIONS`. `IDENTITY(1,1)` |
| `RecipientUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `NotificationType` | `varchar(50)` | No | — |
| `Title` | `nvarchar(150)` | No | — |
| `Message` | `nvarchar(1000)` | No | — |
| `RelatedEntityType` | `varchar(50)` | Yes | — |
| `RelatedEntityID` | `int` | Yes | — |
| `IsRead` | `bit` | No | Defaults to `0` |
| `CreatedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `ReadAt` | `datetime2(0)` | Yes | Must be `NULL` when `IsRead = 0`. A timestamp is required when `IsRead = 1`. |

### `dbo.PERMISSIONS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `PermissionID` | `int` | No | Primary key `PK_PERMISSIONS`. `IDENTITY(1,1)` |
| `PermissionCode` | `varchar(100)` | No | Unique key `UQ_PERMISSIONS_Code` |
| `Description` | `nvarchar(255)` | Yes | — |

### `dbo.PURCHASE_BUDGETS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `BudgetID` | `int` | No | Primary key `PK_PURCHASE_BUDGETS`. `IDENTITY(1,1)` |
| `BudgetYear` | `int` | No | Unique key `UQ_PURCHASE_BUDGETS_Year`. Must be between `2000` and `2100`, inclusive. |
| `BudgetAmount` | `decimal(14,2)` | No | Must be nonnegative |
| `IsActive` | `bit` | No | Defaults to `1` |
| `CreatedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `CreatedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `UpdatedAt` | `datetime2(0)` | Yes | — |

### `dbo.PURCHASING_DR_TRACKING`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `DRID` | `int` | No | Primary key `PK_PURCHASING_DR_TRACKING`. Foreign key to `dbo.DELIVERY_RECEIPTS.DRID` |
| `POID` | `int` | No | Part of unique key `UQ_PURCHASING_SUPPLIER_DR`. Foreign key to `dbo.PURCHASE_ORDERS.POID` |
| `SupplierDRNumber` | `nvarchar(100)` | No | Part of unique key `UQ_PURCHASING_SUPPLIER_DR` |
| `RecordedByUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `ReplacementRequestedAt` | `datetime2(7)` | Yes | — |

### `dbo.PURCHASING_FOLLOWUPS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `FollowupID` | `int` | No | Primary key `PK_PURCHASING_FOLLOWUPS`. `IDENTITY(1,1)` |
| `POID` | `int` | No | Part of unique key `UQ_PURCHASING_FOLLOWUP_DAY`. Foreign key to `dbo.PURCHASE_ORDERS.POID` |
| `ReminderDate` | `date` | No | Part of unique key `UQ_PURCHASING_FOLLOWUP_DAY` |
| `Message` | `nvarchar(2000)` | No | — |
| `SentAt` | `datetime2(7)` | Yes | — |
| `SentByUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |

### `dbo.PURCHASING_PO_TRACKING`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `POID` | `int` | No | Primary key `PK_PURCHASING_PO_TRACKING`. Foreign key to `dbo.PURCHASE_ORDERS.POID` |
| `ExpectedDate` | `date` | Yes | — |
| `DispatchedAt` | `datetime2(7)` | Yes | — |
| `DecisionReason` | `nvarchar(1000)` | Yes | — |
| `ReceivedBeforeOrder` | `int` | No | Defaults to `0` |

### `dbo.REPORT_AUDIT_LOGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `ReportAuditID` | `bigint` | No | Primary key `PK_REPORT_AUDIT_LOGS`. `IDENTITY(1,1)` |
| `ActorUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `ActorRole` | `nvarchar(100)` | No | — |
| `ReportCode` | `varchar(60)` | No | — |
| `ActionType` | `varchar(30)` | No | — |
| `FilterSummary` | `nvarchar(1000)` | Yes | — |
| `RowCount` | `int` | Yes | — |
| `CreatedAt` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.REQUISITION_DETAILS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RequisitionDetailID` | `int` | No | Primary key `PK_REQUISITION_DETAILS`. `IDENTITY(1,1)` |
| `RequisitionID` | `int` | No | Foreign key to `dbo.REQUISITIONS.RequisitionID` |
| `ItemID` | `int` | No | Foreign key to `dbo.ITEMS.ItemID` |
| `QuantityRequested` | `int` | No | Must be greater than `0` |
| `QuantityApproved` | `int` | Yes | When provided, must be between `0` and `QuantityRequested`, inclusive. |
| `Status` | `varchar(30)` | No | Defaults to `Pending`. Allowed values are `Pending`, `Approved`, `Rejected`, `Cancelled`, `Partially Fulfilled`, and `Fulfilled`. |

### `dbo.REQUISITIONS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RequisitionID` | `int` | No | Primary key `PK_REQUISITIONS`. `IDENTITY(1,1)` |
| `RequestorUserID` | `int` | No | Foreign key to `dbo.USERS.UserID` |
| `DepartmentHeadUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `RequestDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `RequiredDate` | `date` | No | Must be on or after the calendar date of `RequestDate`. |
| `Justification` | `nvarchar(500)` | Yes | — |
| `Status` | `varchar(30)` | No | Defaults to `Pending`. Allowed values are `Pending`, `Approved`, `Rejected`, `Cancelled`, and `Fulfilled`. |
| `RejectionReason` | `nvarchar(500)` | Yes | — |
| `ArchivedAt` | `datetime` | Yes | — |
| `ApprovalSignatureData` | `nvarchar(max)` | Yes | — |
| `ApprovedDate` | `datetime2(7)` | Yes | — |

### `dbo.ROLE_PERMISSIONS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RoleID` | `int` | No | Part of composite primary key `PK_ROLE_PERMISSIONS`. Foreign key to `dbo.ROLES.RoleID` |
| `PermissionID` | `int` | No | Part of composite primary key `PK_ROLE_PERMISSIONS`. Foreign key to `dbo.PERMISSIONS.PermissionID` |

### `dbo.ROLES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `RoleID` | `int` | No | Primary key `PK_ROLES`. `IDENTITY(1,1)` |
| `RoleName` | `nvarchar(50)` | No | Unique key `UQ_ROLES_RoleName` |
| `Description` | `nvarchar(255)` | Yes | — |
| `IsActive` | `bit` | No | Defaults to `1` |

### `dbo.SYSTEM_SETTINGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `SettingKey` | `varchar(50)` | No | Primary key `PK_SYSTEM_SETTINGS` |
| `SettingValue` | `nvarchar(200)` | No | — |
| `UpdatedAt` | `datetime2(7)` | No | Defaults to `SYSDATETIME()` |

### `dbo.UNIT_OF_MEASURES`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `UomID` | `int` | No | Primary key `PK_UNIT_OF_MEASURES`. `IDENTITY(1,1)` |
| `UomName` | `varchar(20)` | No | Unique key `UQ_UNIT_OF_MEASURES_Name` |
| `IsActive` | `bit` | No | Defaults to `1` |
| `CreatedAt` | `datetime2(7)` | No | Defaults to `SYSDATETIME()` |

### `dbo.USER_AUDIT_LOGS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `AuditID` | `bigint` | No | Primary key `PK_USER_AUDIT_LOGS`. `IDENTITY(1,1)` |
| `ActorUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `TargetUserID` | `int` | Yes | Foreign key to `dbo.USERS.UserID` |
| `ActionType` | `varchar(50)` | No | — |
| `Description` | `nvarchar(500)` | Yes | — |
| `IPAddress` | `varchar(45)` | Yes | — |
| `ActionDate` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |

### `dbo.USERS`

| Column | Data type | Nullable | Key or constraint |
|---|---|---|---|
| `UserID` | `int` | No | Primary key `PK_USERS`. `IDENTITY(1,1)` |
| `LastName` | `nvarchar(50)` | No | — |
| `FirstName` | `nvarchar(50)` | No | — |
| `MiddleName` | `nvarchar(50)` | Yes | — |
| `Username` | `nvarchar(50)` | No | Unique key `UQ_USERS_Username` |
| `PasswordHash` | `varchar(255)` | No | — |
| `Email` | `nvarchar(254)` | No | Unique key `UQ_USERS_Email` |
| `RoleID` | `int` | No | Foreign key to `dbo.ROLES.RoleID` |
| `IsActive` | `bit` | No | Defaults to `1` |
| `FailedLoginAttempts` | `int` | No | Defaults to `0`. Must be nonnegative. |
| `LockoutEnd` | `datetime2(0)` | Yes | — |
| `MustChangePassword` | `bit` | No | Defaults to `1` |
| `PasswordChangedAt` | `datetime2(0)` | Yes | — |
| `DateCreated` | `datetime2(0)` | No | Defaults to `SYSDATETIME()` |
| `LastLogin` | `datetime2(0)` | Yes | — |



## Data Dictionary

The data dictionary explains what the database tables and fields represent in the JustMakeOverSalon System.

### Purchasing and Receiving

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `ITEMS` | The catalog of supplies used by the salon. | `ItemCode` identifies the item in the app. `UnitOfMeasure` tells staff how to count it. `ReorderPoint` is the stock level used to flag replenishment. |
| `REPLENISHMENT_REQUESTS` | Requests for additional stock. | `QuantityNeeded` is the amount requested. `QuantityReceived` tracks how much has arrived. `OriginRequisitionID` identifies the internal requisition that triggered the shortage, when applicable. |
| `PURCHASE_REQUESTS` | Requests to buy stock for a replenishment. | `RepFID` identifies the replenishment request. `CreatedByUserID` identifies who created the purchase request. `Status` shows its current stage. |
| `SUPPLIERS` | Supplier names, codes, contact information, and active status. | `SupplierCode` is the supplier's unique code. `IsActive` indicates whether the supplier record is active. |
| `SUPPLIER_QUOTATIONS` | Prices quoted by suppliers for a purchase request. | `QuotedPrice` records the offered price. `IsRecommended` indicates whether the quote was marked as recommended. `DateQuoted` records when the quotation was entered. |
| `PURCHASE_ORDERS` | Orders placed with suppliers, including quantities, prices, and approval information. | `QuantityOrdered` is the number of units ordered. `UnitPrice` is the price per unit. `TotalAmount` is the quantity multiplied by the unit price. `ApprovedByUserID` identifies the approver when recorded. |
| `PO_PR_Mapping` | Links between purchase orders and purchase requests. | Each `POID` and `PRID` pair identifies one link between an order and a request. |
| `DELIVERY_RECEIPTS` | Records of supplier deliveries checked against purchase orders. | `POID` identifies the order. `DeliveryDate` records the delivery date. `Status` records the delivery outcome, and `Notes` holds optional comments. |
| `DELIVERY_RECEIPT_DETAILS` | Item-level counts from a supplier delivery check. | `QuantityDelivered` is the count delivered. `QuantityAccepted` and `QuantityRejected` record the inspection results. `Remarks` holds optional item-level notes. |
| `RECEIVING_MEMOS` | Records of supplier deliveries received into the system. | `DRID` identifies the checked delivery receipt. `ReceivedByUserID` identifies who recorded the receipt. `InventoryUpdated` indicates whether stock was updated. |
| `RECEIVING_MEMO_DETAILS` | Items and quantities recorded on each receiving memo. | `RMID` identifies the memo, `ItemID` identifies the item, and `QuantityReceived` records how many units were received. |


### Inventory and Requisition

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `CATEGORIES` | Groups used to organize the item catalog. | `CategoryID` identifies the category. `CategoryName` is its display name. `IsActive` indicates whether the category is active. |
| `UNIT_OF_MEASURES` | Units of measure available in the system. | `UomName` is the unit name, such as bottle or tube. `IsActive` indicates whether the unit is active. |
| `INVENTORY` | Current stock balances for each item. | `QuantityOnHand` is the total stock held. `QuantityReserved` is the portion set aside for requests. Available stock is the difference between these two values. `LastUpdated` records when the balance was last updated. |
| `INVENTORY_LOGS` | History of stock movements and adjustments. | `TransactionType` describes the movement. `QuantityChange` records the increase or decrease. `PreviousQuantity` and `NewQuantity` show the balance before and after the change. |
| `INVENTORY_RESERVATIONS` | Stock set aside for individual requisition lines. | `RequisitionDetailID` identifies the requisition line. `QuantityReserved` records the amount set aside. `Status` tracks whether the reservation is active, fulfilled, cancelled, or released. |
| `REQUISITIONS` | Internal requests for salon supplies. | `RequestorUserID` identifies who submitted the request. `RequiredDate` is when the items are needed. `Justification` explains the need, and `Status` tracks the request's progress. |
| `REQUISITION_DETAILS` | The individual items on each requisition. | `ItemID` identifies the requested item. `QuantityRequested` is the amount asked for. `QuantityApproved` records the approved amount when available, and `Status` tracks the individual line. |


### Internal Delivery and Signatures

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `DELIVERIES` | Internal deliveries that fulfill requisitions. | `RequisitionID` identifies the request being fulfilled. `ARCode` is the acknowledgement reference. `Status` tracks whether the delivery is generated, issued, or completed. |
| `DELIVERY_ITEMS` | Individual items included in an internal delivery. | `DeliveryID` identifies the delivery. `RequisitionDetailID` identifies the original request line. `Quantity` records how many units are included. |
| `ACKNOWLEDGEMENT_RECEIPTS` | Acknowledgement records for items issued against a requisition. | `IssuedByUserID` identifies who issued the items. `ReceivedByUserID` identifies who received them. `ESignatureData` stores the electronic signature. |
| `ACKNOWLEDGEMENT_RECEIPT_DETAILS` | Item quantities recorded on each acknowledgement receipt. | `ARID` identifies the receipt. `ItemID` identifies the item. `QuantityIssued` records the number of units issued. |
| `DELIVERY_SIGNATURE_HISTORY` | Historical signatures for internal deliveries. | `Stage` identifies whether the signature was captured when items were issued or received. `UserID` identifies the signer. `SignedAt` records the signing time. |
| `DOCUMENT_SIGNATURE_STAGES` | Signing steps configured for different document types. | `DocumentType` identifies the kind of document. `StageLabel` names the signing step. `PermissionCodes` records the permissions associated with that step. |
| `DOCUMENT_SIGNATURES` | Signatures recorded for specific documents and signing stages. | `DocumentType` and `DocumentID` identify the document. `Stage` identifies the signing step. `SignerUserID` identifies the signer, and `RevokedAt` records when a signature was revoked, if applicable. |



### Purchasing Tracking and Email

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `PURCHASE_BUDGETS` | Annual purchasing budgets. | `BudgetYear` identifies the year covered. `BudgetAmount` is the amount set aside for purchasing. |
| `PURCHASING_PO_TRACKING` | Dispatch and expected delivery information for purchase orders. | `POID` identifies the order. `ExpectedDate` is the expected delivery date. `DispatchedAt` records when the order was dispatched. |
| `PURCHASING_DR_TRACKING` | Supplier delivery references and replacement tracking. | `DRID` identifies the system's delivery receipt. `SupplierDRNumber` is the supplier's receipt number. `ReplacementRequestedAt` records when a replacement was requested, if applicable. |
| `PURCHASING_FOLLOWUPS` | Reminders and communications about supplier orders. | `POID` identifies the order being followed up. `ReminderDate` is the scheduled date. `SentAt` records when the follow-up was sent. |
| `EMAIL_LOGS` | Records of purchasing emails and their delivery status. | `EmailType` identifies the kind of message. `RecipientEmail` records the destination. `EmailStatus` indicates whether sending is pending, succeeded, or failed. |
| `EMAIL_SETTINGS` | Configuration for outgoing email. | `SenderEmail` is the sending address. `SmtpHost` and `SmtpPort` identify the outgoing mail server. `UseStartTls` controls whether the connection uses STARTTLS. |

### Users and Access Control

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `USERS` | User accounts, assigned roles, and sign-in state. | `Username` identifies the sign-in account. `RoleID` identifies the assigned role. `IsActive` indicates whether the account is active, and `LockoutEnd` records when a temporary lockout expires. |
| `ROLES` | Named roles that group permissions. | `RoleName` is the role's display name. `Description` explains its purpose, and `IsActive` indicates whether the role is active. |
| `PERMISSIONS` | Individual permissions for system actions. | `PermissionCode` identifies the action that can be granted. `Description` explains what the permission allows. |
| `ROLE_PERMISSIONS` | Links between roles and permissions. | Each `RoleID` and `PermissionID` pair records one permission granted to a role. |
| `USER_AUDIT_LOGS` | History of actions involving user accounts. | `ActorUserID` identifies who performed the action, when recorded. `TargetUserID` identifies the account affected. `ActionType` and `ActionDate` describe what happened and when. |

### Notifications, Reports, and System Settings

| Table | What it stores | Key fields and what they mean |
|---|---|---|
| `NOTIFICATIONS` | Alerts sent to users about system events. | `RecipientUserID` identifies who receives the alert. `Title` and `Message` contain the alert text. `IsRead` and `ReadAt` track whether and when it was read. |
| `REPORT_AUDIT_LOGS` | History of actions involving reports. | `ActorUserID` identifies who performed the action. `ReportCode` identifies the report, `ActionType` describes the action, and `FilterSummary` records the filters when available. |
| `SYSTEM_SETTINGS` | Named configuration values for the application. | `SettingKey` identifies the setting. `SettingValue` stores its configured value. `UpdatedAt` records the most recent update. |



## SQL Scripts and Migrations

The SQL scripts for `JustMakeOverSalonDB` are maintained in the `Database/` folder of the application source repository. A migration is a versioned SQL script that changes the database structure or behavior.

| Location in the App repository | Purpose |
|---|---|
| `Database/FullSetup.sql` | Consolidated SQL setup script for the database. |
| `Database/Migrations/V000_BaseSchema.sql` | Defines the base database schema. |
| `Database/Migrations/` | Contains the versioned scripts that extend the base schema and update stored procedures and other database objects. |

The project archive includes migrations through `V042_NotificationFlowAndRedirectFixes.sql`. The following scripts cover changes verified during the project setup:

| Migration | Purpose |
|---|---|
| `V031_DeliveryReceiptPrint.sql` | Adds delivery receipt printing support. |
| `V032_ArDigitalSignatures.sql` | Adds digital signatures to the requisition approval and internal delivery workflow. |
| `V033_BusinessDocumentPrints.sql` | Adds procedures for printable business documents, including the return slip for a rejected supplier delivery. |
| `V034_DigitalSignatures.sql` | Adds shared digital signature functionality. |
| `V035_ReportsModule.sql` | Adds database support for the Reports module. |
| `V036_DeliveryScopingAndNotifications.sql` | Updates which delivery records users can access and adjusts delivery notifications. |
| `V037_CompleteDocumentSignatures.sql` | Extends document signing support. |
| `V038_AuditReportFormatting.sql` | Updates the output used for audit reports. |
| `V039_PurchaseOrderEmailLogs.sql` | Adds logging for purchase order email activity. |
| `V040_EmailSettings.sql` | Adds database storage for outgoing email settings. |
| `V041_PermissionAuditFixes.sql` | Updates permission checks and auditing. |
| `V042_NotificationFlowAndRedirectFixes.sql` | Updates notification behavior and navigation to related records. |

The schema documented above was exported from the working SQL Server database using SQL Server Management Studio (SSMS). The versioned scripts in the App repository provide the history of changes that produced that schema.



## Stored Procedures

A stored procedure is a named SQL routine saved in the database. The JustMakeOverSalon app calls stored procedures to perform operations and retrieve data for its screens and printable documents.

### Business Document Printing

These procedures are defined in `Database/Migrations/V033_BusinessDocumentPrints.sql` in the application source repository.

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Purchasing_GetPurchaseOrderPrint` | Retrieves the data used to print a purchase order. |
| `dbo.usp_Requisition_GetPrint` | Retrieves the data used to print a requisition. |
| `dbo.usp_Receiving_GetPrint` | Retrieves the data used to print a receiving memo. |
| `dbo.usp_Inventory_GetStockCard` | Retrieves the inventory movement history used for an item's stock card. |
| `dbo.usp_Purchasing_GetReturnSlip` | Retrieves the data used to print a return slip for a rejected supplier delivery. |
| `dbo.usp_Delivery_GetCorrectionReport` | Retrieves the data used for an internal delivery correction report. |
| `dbo.usp_Inventory_GetReplenishmentPrint` | Retrieves the data used to print a replenishment request. |


### Inventory and Requisition

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Inventory_AdjustStock` | Records a manual adjustment to an item's stock balance. |
| `dbo.usp_Inventory_CheckReorderPoint` | Checks an item's stock against its reorder point to determine whether replenishment is needed. |
| `dbo.usp_Inventory_GetLogs` | Retrieves inventory transaction history. |
| `dbo.usp_Inventory_GetRepFs` | Retrieves inventory replenishment requests. |
| `dbo.usp_Inventory_IssueStock` | Records stock issued from inventory. |
| `dbo.usp_Inventory_ReceiveStock` | Records stock received into inventory. |
| `dbo.usp_Requisition_Approve` | Processes approval of an internal requisition. |
| `dbo.usp_Requisition_ApproveWithSignature` | Processes requisition approval with an electronic signature. |
| `dbo.usp_Requisition_Cancel` | Cancels a requisition. |
| `dbo.usp_Requisition_Reject` | Records the rejection of a requisition. |




### Purchasing and Receiving

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Purchasing_ApprovePO` | Processes approval of a purchase order. |
| `dbo.usp_Purchasing_ApprovePOWithSignature` | Processes purchase order approval with an electronic signature. |
| `dbo.usp_Purchasing_BeginEmailLog` | Creates a log entry before sending a purchasing email. |
| `dbo.usp_Purchasing_CompleteEmailLog` | Updates the email log with the outcome of a send attempt. |
| `dbo.usp_Purchasing_GetCheckedDRQueue` | Retrieves checked supplier delivery receipts awaiting receiving. |
| `dbo.usp_Purchasing_ReceiveCheckedDR` | Processes receipt of a supplier delivery that has already been checked. |
| `dbo.usp_Purchasing_ReconcileCancelledDemand` | Reconciles purchasing records when the underlying demand is cancelled. |
| `dbo.usp_Purchasing_SetBudget` | Sets the purchasing budget for a given year. |
| `dbo.usp_Receiving_GetPending` | Retrieves supplier deliveries pending receipt. |
| `dbo.usp_Receiving_ReceiveCheckedDRWithSignature` | Processes a checked supplier delivery receipt and captures the receiver's signature. |
| `dbo.usp_Receiving_ReceiveWithSignature` | Records receipt of a supplier delivery with an electronic signature. |



### Internal Delivery

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Delivery_GetOverview` | Retrieves records for the internal delivery screen. |
| `dbo.usp_Delivery_GenerateAR` | Creates an acknowledgement record for an allocated requisition. |
| `dbo.usp_Delivery_MarkIssued` | Records that items have been issued to the requestor. |
| `dbo.usp_Delivery_MarkIssuedWithSignature` | Records issuance with the issuing user's electronic signature. |
| `dbo.usp_Delivery_Complete` | Processes completion of an internal delivery. |
| `dbo.usp_Delivery_CompleteWithSignature` | Processes delivery completion with the requestor's electronic signature. |
| `dbo.usp_Delivery_GetReceipt` | Retrieves acknowledgement receipt details for an internal delivery. |
| `dbo.usp_Delivery_GetSignature` | Retrieves stored signature data for an internal delivery. |
| `dbo.usp_Delivery_NoteDiscrepancy` | Records a discrepancy reported for an internal delivery. |
| `dbo.usp_Delivery_RecordCorrection` | Records a correction to an internal delivery. |
| `dbo.usp_Delivery_RecordCorrectionWithSignature` | Records a delivery correction with an electronic signature. |
| `dbo.usp_Delivery_Reissue` | Returns a delivery to the issuance workflow after a correction. |



### Purchasing Workspace

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_PurchasingWorkspace_Load` | Loads data for the Purchasing workspace. |
| `dbo.usp_PurchasingWorkspace_Action` | Processes actions submitted from the Purchasing workspace. |
| `dbo.usp_PurchasingWorkspace_ActionWithDeliveryReference` | Processes workspace actions that include a supplier delivery reference. |
| `dbo.usp_PurchasingWorkspace_ActionWithRemoval` | Processes workspace actions that include record removal. |

### Document Signatures

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_DocumentSignature_Get` | Retrieves signatures associated with a document. |
| `dbo.usp_DocumentSignature_GetPrintPack` | Retrieves signature information for printable documents. |
| `dbo.usp_DocumentSignature_Sign` | Records a signature for a document's signing stage. |
| `dbo.usp_DocumentSignature_Revoke` | Revokes a recorded signature. |
| `dbo.usp_DocumentSignature_Verify` | Checks the integrity of a signed document against its recorded hash. |

### Sign-In and Access Control

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Login_GetUser` | Retrieves account information needed during sign-in. |
| `dbo.usp_Login_Failed` | Records a failed sign-in attempt. |
| `dbo.usp_Login_Succeeded` | Updates the account after a successful sign-in. |
| `dbo.usp_GetUserPermissions` | Retrieves the permissions granted to a user. |
| `dbo.usp_User_AssignRole` | Assigns a role to a user account. |

### Reports and Audit

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Report_GetFilterOptions` | Retrieves available report filter options. |
| `dbo.usp_Report_Inventory` | Retrieves data for the inventory report. |
| `dbo.usp_Report_Requisition` | Retrieves data for the requisition report. |
| `dbo.usp_Report_Replenishment` | Retrieves data for the replenishment report. |
| `dbo.usp_Report_Purchasing` | Retrieves data for the purchasing report. |
| `dbo.usp_Report_Receiving` | Retrieves data for the receiving report. |
| `dbo.usp_Report_Delivery` | Retrieves data for the internal delivery report. |
| `dbo.usp_Report_Audit` | Retrieves data for the audit report. |
| `dbo.usp_Report_LogAction` | Records a report-related action in the audit log. |

### Email Settings

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Settings_GetEmailSettings` | Retrieves the saved outgoing email settings. |
| `dbo.usp_Settings_SaveEmailSettings` | Saves outgoing email settings. |
| `dbo.usp_Email_GetRuntimeConfig` | Retrieves the configuration the application uses when sending email. |



### Additional Procedures Verified in SSMS

The following procedures were also present in the installed `JustMakeOverSalonDB` database.

#### Inventory and Requisition

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Inventory_CreateItem` | Creates an item in the inventory catalog. |
| `dbo.usp_Inventory_GetAll` | Retrieves the inventory listing. |
| `dbo.usp_Inventory_GetCategories` | Retrieves inventory item categories. |
| `dbo.usp_Inventory_GetNextItemCode` | Retrieves the next item code for a new inventory item. |
| `dbo.usp_Inventory_GetOverview` | Retrieves information for the inventory overview. |
| `dbo.usp_Inventory_GetPanel` | Retrieves data for an inventory panel. |
| `dbo.usp_Inventory_GetReservations` | Retrieves stock reservation records. |
| `dbo.usp_Inventory_ReleaseStock` | Releases reserved stock. |
| `dbo.usp_Inventory_ReserveStock` | Reserves stock for a requisition. |
| `dbo.usp_Inventory_SaveCategory` | Saves an inventory category. |
| `dbo.usp_Inventory_UpdateFromDelivery` | Updates inventory based on delivery information. |
| `dbo.usp_Inventory_UpdateItem` | Updates an existing inventory item. |
| `dbo.usp_Requisition_GetStaleReservations` | Retrieves requisition reservations flagged as stale. |

#### Purchasing, Suppliers, Receiving, and Delivery

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Purchasing_CreatePO` | Creates a purchase order. |
| `dbo.usp_Purchasing_CreatePR` | Creates a purchase request. |
| `dbo.usp_Purchasing_SaveQuotation` | Saves a supplier quotation. |
| `dbo.usp_Suppliers_GetAll` | Retrieves supplier records. |
| `dbo.usp_Suppliers_Save` | Saves a supplier record. |
| `dbo.usp_Receiving_CreateRM` | Creates a receiving memo. |
| `dbo.usp_Receiving_GetHistory` | Retrieves receiving history. |
| `dbo.usp_Receiving_GetItems` | Retrieves item details for the receiving workflow. |
| `dbo.usp_Delivery_RecordDR` | Records a delivery receipt. |
| `dbo.usp_Delivery_SaveDetail` | Saves delivery detail information. |

#### Users, Roles, and Permissions

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Permissions_GetAll` | Retrieves the list of available permissions. |
| `dbo.usp_Role_Create` | Creates a role. |
| `dbo.usp_Role_SetPermissions` | Sets the permissions assigned to a role. |
| `dbo.usp_Role_Update` | Updates an existing role. |
| `dbo.usp_Roles_GetAll` | Retrieves the list of roles. |
| `dbo.usp_User_AdminResetPassword` | Handles an administrator-initiated password reset. |
| `dbo.usp_User_ChangePassword` | Handles a password change for a user account. |
| `dbo.usp_User_Create` | Creates a user account. |
| `dbo.usp_User_Deactivate` | Deactivates a user account. |
| `dbo.usp_User_SetActive` | Sets the active status of a user account. |
| `dbo.usp_User_UpdateDetails` | Updates a user's account details. |
| `dbo.usp_Users_GetAll` | Retrieves the user account listing. |

#### Notifications, Dashboard, Audit, and Settings

| Stored procedure | Purpose |
|---|---|
| `dbo.usp_Notification_Create` | Creates a notification. |
| `dbo.usp_Notification_MarkRead` | Marks a notification as read. |
| `dbo.usp_Notifications_GetByUser` | Retrieves notifications for a user. |
| `dbo.usp_Notifications_MarkRead` | Updates notification read status. |
| `dbo.usp_Dashboard_GetSummary` | Retrieves summary information for the dashboard. |
| `dbo.usp_Audit_LogAction` | Records an action in the audit log. |
| `dbo.usp_Settings_GetPreferences` | Retrieves saved application preferences. |
| `dbo.usp_Settings_GetUoMs` | Retrieves the available units of measure. |
| `dbo.usp_Settings_SavePreferences` | Saves application preferences. |
| `dbo.usp_Settings_SaveUom` | Saves a unit of measure. |
