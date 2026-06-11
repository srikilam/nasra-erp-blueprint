# Product Management API Contract

Version: 0.5  
Domain: Inventory

## Purpose

กำหนด API Contract ของ Product Management เพื่อให้ AI สามารถสร้าง Backend API, DTO, Validation และ Permission ได้ตรงตาม Blueprint

## Base Path

/api/v1/products

## Endpoint Summary

| Method | Endpoint | Action | Permission |
|---|---|---|---|
| GET | /api/v1/products | List products | product.view |
| GET | /api/v1/products/{id} | Get product detail | product.view |
| POST | /api/v1/products | Create product | product.create |
| PUT | /api/v1/products/{id} | Update product | product.update |
| DELETE | /api/v1/products/{id} | Delete product | product.delete |
| POST | /api/v1/products/{id}/activate | Activate product | product.activate |
| POST | /api/v1/products/{id}/deactivate | Deactivate product | product.deactivate |
| POST | /api/v1/products/{id}/reactivate | Reactivate product | product.reactivate |
| POST | /api/v1/products/{id}/obsolete | Mark obsolete | product.obsolete |

## Main Rules

- Product code ต้องไม่ซ้ำ
- SKU ต้องไม่ซ้ำถ้ามีการระบุ
- Delete ได้เฉพาะสินค้า DRAFT
- ห้าม Delete ถ้ามี Transaction
- ACTIVE เท่านั้นที่นำไปใช้ใน Transaction ใหม่ได้
- OBSOLETE ห้ามกลับมา ACTIVE

## Error Codes

| Code | HTTP Status | Meaning |
|---|---:|---|
| PRODUCT_CODE_DUPLICATE | 409 | Product code already exists |
| PRODUCT_SKU_DUPLICATE | 409 | Product SKU already exists |
| PRODUCT_NOT_FOUND | 404 | Product not found |
| PRODUCT_CANNOT_DELETE | 400 | Product used in transaction cannot be deleted |
| PRODUCT_INVALID_STATUS_TRANSITION | 400 | Invalid product status transition |
| PRODUCT_REQUIRED_FIELD_MISSING | 422 | Required field is missing |