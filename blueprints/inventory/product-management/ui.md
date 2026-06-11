# Product Management UI Contract

Version: 0.6  
Domain: Inventory

## Purpose

กำหนดหน้าจอและพฤติกรรมของ UI สำหรับ Product Management เพื่อให้ AI สามารถสร้าง Frontend ได้ตรงตาม Blueprint

## Pages

| Page | Route | Permission |
|---|---|---|
| Product List | /inventory/products | product.view |
| Create Product | /inventory/products/create | product.create |
| Product Detail | /inventory/products/:id | product.view |
| Edit Product | /inventory/products/:id/edit | product.update |

## Product List

### Columns

| Column | Description |
|---|---|
| code | Product Code |
| name | Product Name |
| product_type | Product Type |
| category | Category |
| unit | Unit |
| status | Status |
| updated_at | Last Updated |

### Search Fields

- code
- name
- sku
- barcode

### Filters

- status
- product_type
- category_id
- unit_id
- brand_id

### Actions

- Create Product
- View
- Edit

## Product Form

### Section 1: Basic Information

| Field | Type | Required |
|---|---|---:|
| code | text | No |
| name | text | Yes |
| description | textarea | No |
| product_type | select | Yes |

### Section 2: Classification

| Field | Type | Required |
|---|---|---:|
| category_id | select | No |
| unit_id | select | Yes |
| brand_id | select | No |

### Section 3: Inventory and Tax

| Field | Type | Required |
|---|---|---:|
| sku | text | No |
| barcode | text | No |
| tax_type | select | Yes |
| cost_method | select | Yes |

## Product Detail Actions

| Action | Visible When | Permission |
|---|---|---|
| Edit | Always | product.update |
| Activate | DRAFT | product.activate |
| Deactivate | ACTIVE | product.deactivate |
| Reactivate | INACTIVE | product.reactivate |
| Mark Obsolete | ACTIVE / INACTIVE | product.obsolete |
| Delete | DRAFT | product.delete |

## UI Rules

- ถ้าไม่กรอก Product Code ระบบ generate ให้อัตโนมัติ
- Product status เริ่มต้นเป็น DRAFT
- ปุ่ม Activate แสดงเฉพาะสินค้า DRAFT
- ปุ่ม Deactivate แสดงเฉพาะสินค้า ACTIVE
- ปุ่ม Reactivate แสดงเฉพาะสินค้า INACTIVE
- ปุ่ม Delete แสดงเฉพาะสินค้า DRAFT
- สินค้า OBSOLETE แก้ไขหรือเปิดใช้งานกลับไม่ได้