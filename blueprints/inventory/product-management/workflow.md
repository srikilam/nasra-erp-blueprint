# Product Management Workflow

Version: 0.4  
Domain: Inventory

## Purpose

อธิบายวงจรชีวิตของ Product ตั้งแต่สร้างสินค้า เปิดใช้งาน ปิดใช้งาน และเลิกใช้ เพื่อให้ AI สามารถสร้าง Workflow, Validation และ Permission ได้ถูกต้อง

---

## Product Lifecycle

```text
Create Product
      ↓
    DRAFT
      ↓ activate
    ACTIVE
      ↓ deactivate
   INACTIVE
      ↓ reactivate
    ACTIVE

ACTIVE / INACTIVE
      ↓ mark obsolete
   OBSOLETE