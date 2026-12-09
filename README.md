# MK_Shop เพิ่มประเภทสินค้าแล้ว
Created by 


## Project setup
```
npm install
```

### Compiles and hot-reloads for development
```
npm run serve
```

### Compiles and minifies for production
```
npm run build
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

## ระบบสั่งอาหาร MK Shop เพิ่มประเภทสินค้าเรียบร้อยแล้ว 

## ตั้งค่าฐานข้อมูล
1. เปิด Apache และ MySQL ใน XAMPP
2. สร้างฐานข้อมูลชื่อ `mk_shop` โดยใช้ character set `utf8mb4`
3. Import ไฟล์ `php_api/database/mk_shop.sql` ผ่าน phpMyAdmin
4. ตรวจสอบค่าการเชื่อมต่อฐานข้อมูลใน `php_api/condb.php`
5. สร้างบัญชีผู้ดูแลของตัวเองในตาราง `employees` ผ่าน phpMyAdmin (ไฟล์ SQL ไม่มีบัญชีหรือรหัสผ่านเริ่มต้น)

ไฟล์ SQL ตั้งต้นมีหมวดหมู่เนื้อสัตว์ ผัก และเครื่องดื่ม พร้อมความสัมพันธ์ระหว่างสินค้าและหมวดหมู่ รวมถึงสินค้าเครื่องดื่มตัวอย่าง 5 รายการพร้อมรูปภาพใน `php_api/uploads`
ตำแหน่ง API ตั้งค่าเริ่มต้นไว้ใน `src/api.js`; หากย้ายโฟลเดอร์โปรเจกต์ ให้กำหนด `VUE_APP_API_BASE_URL` ให้ตรงกับตำแหน่ง `php_api`
