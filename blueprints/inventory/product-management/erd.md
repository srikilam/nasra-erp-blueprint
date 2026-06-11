# Product Management ERD

Version: 0.3  
Domain: Inventory

## Purpose

ออกแบบ Data Model และความสัมพันธ์ของ Product Management เพื่อให้ AI เข้าใจโครงสร้างฐานข้อมูลก่อน Generate ระบบจริง

---

## Entities

### 1. products

ตารางหลักสำหรับเก็บข้อมูลสินค้า

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | string | รหัสสินค้า |
| name | string | ชื่อสินค้า |
| description | text | รายละเอียด |
| product_type | enum | STOCK / SERVICE / RAW_MATERIAL / FINISHED_GOODS / CONSUMABLE |
| sku | string | SKU |
| category_id | uuid | FK to product_categories |
| unit_id | uuid | FK to product_units |
| brand_id | uuid | FK to product_brands |
| tax_type | enum | VATABLE / NON_VAT / EXEMPT |
| cost_method | enum | FIFO / AVERAGE / SPECIFIC |
| status | enum | DRAFT / ACTIVE / INACTIVE / OBSOLETE |

---

### 2. product_categories

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | string | รหัสหมวดหมู่ |
| name | string | ชื่อหมวดหมู่ |
| parent_id | uuid | หมวดหมู่แม่ |
| status | enum | ACTIVE / INACTIVE |

---

### 3. product_units

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | string | รหัสหน่วย |
| name | string | ชื่อหน่วย |
| symbol | string | สัญลักษณ์ เช่น PCS, BOX, KG |
| status | enum | ACTIVE / INACTIVE |

---

### 4. product_brands

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| code | string | รหัสยี่ห้อ |
| name | string | ชื่อยี่ห้อ |
| status | enum | ACTIVE / INACTIVE |

---

### 5. product_barcodes

ใช้เก็บ Barcode หลายรายการต่อสินค้า เช่น ชิ้น แพ็ค ลัง

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| product_id | uuid | FK to products |
| barcode | string | Barcode |
| unit_id | uuid | FK to product_units |
| conversion_qty | decimal | จำนวนแปลงเป็นหน่วยหลัก |
| is_default | boolean | เป็น barcode หลักหรือไม่ |

---

### 6. product_prices

ใช้เก็บราคาขายหลายประเภท

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| product_id | uuid | FK to products |
| price_type | enum | RETAIL / WHOLESALE / MEMBER / DEALER |
| price | decimal | ราคาขาย |
| currency | string | สกุลเงิน |
| effective_date | date | วันที่เริ่มใช้ราคา |
| expiry_date | date | วันที่สิ้นสุดราคา |

---

### 7. product_suppliers

ใช้เก็บความสัมพันธ์ระหว่างสินค้าและ Supplier

| Field | Type | Description |
|---|---|---|
| id | uuid | Primary key |
| product_id | uuid | FK to products |
| supplier_id | uuid | FK to suppliers |
| supplier_product_code | string | รหัสสินค้าฝั่ง Supplier |
| lead_time_days | integer | ระยะเวลาส่งสินค้า |
| minimum_order_qty | decimal | จำนวนสั่งซื้อขั้นต่ำ |
| is_default | boolean | Supplier หลักหรือไม่ |

---

## Relationship Summary

```text
product_categories 1 ─── N products
product_units      1 ─── N products
product_brands     1 ─── N products

products 1 ─── N product_barcodes
products 1 ─── N product_prices
products 1 ─── N product_suppliers