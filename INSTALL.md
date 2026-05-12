# 📘 คู่มือการติดตั้งระบบ CK-MEMS V.2
**ระบบบริหารจัดการเครื่องมือแพทย์และงานซ่อม (Laravel 12 + Vue 3 + Tailwind 4)**

> คู่มือนี้เขียนสำหรับขั้นตอนการติดตั้งระบบบน Windows โดยใช้ XAMPP แบบละเอียด Step-by-Step

---

## 📋 สิ่งที่ต้องเตรียม (Prerequisites)
ก่อนเริ่มติดตั้ง กรุณาตรวจสอบว่าเครื่องของท่านติดตั้งโปรแกรมเหล่านี้แล้ว:
1.  **XAMPP**: เวอร์ชันที่รองรับ PHP 8.2 ขึ้นไป (ดาวน์โหลด: [apachefriends.org](https://www.apachefriends.org/))
2.  **Composer**: ตัวจัดการ Library สำหรับ PHP (ดาวน์โหลด: [getcomposer.org](https://getcomposer.org/))
3.  **Node.js**: เวอร์ชัน LTS (ดาวน์โหลด: [nodejs.org](https://nodejs.org/))
4.  **Git**: สำหรับดึงโค้ด (ดาวน์โหลด: [git-scm.com](https://git-scm.com/))

---

## 🚀 ขั้นตอนการติดตั้ง (Installation Steps)

### 1. Clone Project
เปิด **Command Prompt** หรือ **PowerShell** แล้วเข้าไปที่โฟลเดอร์ `htdocs` ของ XAMPP:
```bash
cd C:\xampp\htdocs
git clone https://github.com/nuttapong39/CK-MEMS-V.2.git
cd CK-MEMS-V.2
```

### 2. ติดตั้ง PHP Dependencies
ติดตั้ง Library ต่างๆ ที่จำเป็นสำหรับระบบ:
```bash
composer install
```

### 3. ตั้งค่าไฟล์ Environment
คัดลอกไฟล์ตัวอย่างเพื่อสร้างไฟล์ตั้งค่าจริง:
```bash
copy .env.example .env
```
จากนั้นสร้าง Key สำหรับความปลอดภัยของระบบ:
```bash
php artisan key:generate
php artisan jwt:secret --force
```

### 4. แก้ไขไฟล์ php.ini (สำคัญ)
ระบบต้องการ Extension เฉพาะทาง ให้เปิดไฟล์ `C:\xampp\php\php.ini` และค้นหาบรรทัดต่อไปนี้เพื่อลบเครื่องหมาย `;` ด้านหน้าออก:
- `extension=gd` (สำหรับสร้าง QR Code และจัดการรูปภาพ)
- `extension=intl` (สำหรับจัดการรูปแบบภาษาและตัวเลข)
- `extension=zip` (สำหรับงาน Export ไฟล์ Excel)
- `extension=exif` (สำหรับการอ่านข้อมูลรูปภาพ)

*หลังจากบันทึกไฟล์แล้ว ให้ทำการ **Restart Apache** ใน XAMPP Control Panel*

### 5. ตั้งค่าฐานข้อมูล (Database)
1. เข้าไปที่ **phpMyAdmin** (http://localhost/phpmyadmin)
2. สร้างฐานข้อมูลใหม่ชื่อ: `ck_mems` โดยเลือก Collation เป็น `utf8mb4_unicode_ci`
3. ตรวจสอบในไฟล์ `.env` ว่าการเชื่อมต่อถูกต้อง:
   ```env
   DB_DATABASE=ck_mems
   DB_USERNAME=root
   DB_PASSWORD=
   ```

### 6. รัน Migration และ Seed ข้อมูล
สร้างตารางและข้อมูลพื้นฐาน (Admin, แผนก, รหัสเครื่องมือ):
```bash
php artisan migrate --seed
```
*(ทางเลือก) หากต้องการข้อมูลตัวอย่างเครื่องมือ 55 รายการ: `php artisan ckmems:seed-from-excel`*

### 7. ติดตั้ง Frontend Dependencies
ติดตั้งและ Build ส่วนหน้าจอ (Vue 3 + Tailwind 4):
```bash
npm install
npm run build
```

---

## 🖥️ การเริ่มต้นใช้งาน

### 1. เปิดใช้งาน Server
```bash
php artisan serve
```
เข้าใช้งานผ่านเบราว์เซอร์ที่: [http://127.0.0.1:8000](http://127.0.0.1:8000)

### 2. ข้อมูลเข้าสู่ระบบ (Default Admin)
- **Email:** `admin@ck-mems.local`
- **Password:** `admin1234`

---

## 🛠 การแก้ไขปัญหาเบื้องต้น (Troubleshooting)

| ปัญหา | วิธีแก้ไข |
|---|---|
| **Vite manifest not found** | รันคำสั่ง `npm run build` |
| **SQL Connection Error** | ตรวจสอบว่าเปิด MySQL ใน XAMPP หรือยัง |
| **Extension missing** | ตรวจสอบการเปิดใช้งานใน `php.ini` และ Restart Apache |
| **Permission denied (Linux/Mac)** | รัน `chmod -R 775 storage bootstrap/cache` |

---

## ⏰ ระบบแจ้งเตือนอัตโนมัติ (Cron Job)
เพื่อให้ระบบส่งแจ้งเตือนการสอบเทียบเครื่องมืออัตโนมัติ ให้ตั้งค่าคำสั่งนี้ใน Task Scheduler:
`php artisan ckmems:notify-calibration-due`

---
🎉 **การติดตั้งเสร็จสมบูรณ์!** หากพบปัญหาเพิ่มเติมสามารถเปิด Issue ได้ใน GitHub
