**Overview**

For the database design, I focused on supporting multi-warehouse inventory tracking, supplier relationships, and bundled products. Since the requirements were intentionally incomplete, I made reasonable assumptions and documented the missing details that would need clarification from the product team.
    
**High-Level Design**

The schema is built around the following core entities:

Companies – own and manage warehouses

Warehouses – store inventory for products

Products – uniquely identified by SKU

Inventory – tracks product quantities per warehouse

Inventory Changes – records historical stock movements

Suppliers – provide products

Bundles – products composed of other products

The full SQL schema is provided in the schema.sql file.

**Key Relationships**

A company can have multiple warehouses

A product can exist in multiple warehouses with different quantities

Inventory is modeled as a join table between products and warehouses

Inventory changes are stored separately to support auditing and reporting

Products can be associated with one or more suppliers

Bundles are implemented using a self-referencing relationship on products

**Missing Requirements**

While designing the schema, I identified several areas that would require clarification:

Are SKUs unique globally or per company?

Can a product have multiple suppliers or a single primary supplier?

How should inventory thresholds be defined (per product or per warehouse)?

How should bundled products affect inventory levels?

What events should trigger inventory change records?

Are products shared across companies or company-specific?

**Design Decisions**

Inventory as a join table ensures accurate stock tracking per warehouse

Composite primary keys prevent duplicate inventory records

NUMERIC type for prices avoids floating-point precision issues

Separate inventory_changes table enables historical tracking and audits

Join tables provide flexibility for supplier and bundle relationships

**Assumptions**

Products are global entities

Warehouses maintain independent inventory

Bundles do not store inventory directly

Inventory changes must be auditable