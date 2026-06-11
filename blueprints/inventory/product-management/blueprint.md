# Product Management Blueprint

## 1. Overview

ใช้จัดการข้อมูลสินค้าและบริการที่ใช้ร่วมกับ Inventory, Purchase, Sales และ Finance

## 2. Business Process

- Create Product
- Edit Product
- Deactivate Product
- Search Product

## 3. Master Data

- Product Category
- Product Unit
- Brand
- Tax Type

## 4. Database Design

### products

| Field | Type | Required | Description |
|---|---|---|---|
| id | uuid | yes | Primary key |
| code | string | yes | รหัสสินค้า |
| name | string | yes | ชื่อสินค้า |
| sku | string | no | SKU |
| category_id | uuid | no | หมวดหมู่สินค้า |
| unit_id | uuid | yes | หน่วยนับ |
| status | enum | yes | active/inactive |

## 5. Business Rules

- Product code ห้ามซ้ำ
- SKU ห้ามซ้ำ ถ้ามีการระบุ
- ห้ามลบ Product ที่มี Transaction แล้ว
- Product ที่ inactive ห้ามนำไปใช้สร้างรายการใหม่

## 6. API Design

| Method | Endpoint | Description |
|---|---|---|
| GET | /products | รายการสินค้า |
| GET | /products/{id} | รายละเอียดสินค้า |
| POST | /products | สร้างสินค้า |
| PUT | /products/{id} | แก้ไขสินค้า |
| DELETE | /products/{id} | ลบสินค้า |

## 7. UI Design

- Product List
- Create Product
- Edit Product
- Product Detail

## 8. Permissions

| Role | Permission |
|---|---|
| Admin | manage products |
| Inventory Manager | create/edit products |
| Viewer | view products |

## 9. Reports

- Product Master Report
- Inactive Product Report

## 10. Test Cases

- Create product successfully
- Create product with duplicate code
- Create product with duplicate SKU
- Edit product
- Deactivate product
- Delete product used in transaction

## 11. Version 0.2 - Data Definition

Version 0.2 เพิ่มรายละเอียดเชิงโครงสร้างข้อมูล เพื่อให้ AI สามารถนำไปใช้ Generate Database, API, Form และ Validation ได้

ไฟล์หลัก:

- product.schema.yaml

เนื้อหาที่เพิ่ม:

- Field Definitions
- Enum Definitions
- Code Generation Rule
- Validation Rules
- Search / Filter / Sort Fields
- Sample Data


## 12. Version 0.3 - Data Model / ERD

Version 0.3 เพิ่ม Data Model และ Relationship ของ Product Management

ไฟล์หลัก:

- erd.md
- relationships.yaml

เนื้อหาที่เพิ่ม:

- Product Related Entities
- Product Category
- Product Unit
- Product Brand
- Product Barcode
- Product Price
- Product Supplier
- Relationship Summary
- Business Data Model Rules


## 13. Version 0.4 - Workflow / Business Process

Version 0.4 เพิ่ม Workflow ของ Product Lifecycle

ไฟล์หลัก:

- workflow.md
- workflow.yaml

เนื้อหาที่เพิ่ม:

- Product Status Lifecycle
- Workflow Transition
- Permission Matrix
- Workflow Business Rules
- Audit Log Rules


## 14. Version 0.5 - API Contract

Version 0.5 เพิ่ม API Contract สำหรับ Product Management

ไฟล์หลัก:

- api.contract.yaml
- api.md

เนื้อหาที่เพิ่ม:

- Endpoint List
- Request Body
- Response Body
- Query Parameters
- Permission per Endpoint
- Error Codes
- API Business Rules

## 15. Version 0.6 - UI Contract

Version 0.6 เพิ่ม UI Contract สำหรับ Product Management

ไฟล์หลัก:

- ui.contract.yaml
- ui.md

เนื้อหาที่เพิ่ม:

- Route
- Page List
- List Columns
- Search / Filter
- Form Sections
- Detail Actions
- UI Rules