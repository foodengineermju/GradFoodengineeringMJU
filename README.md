# เว็บไซต์หลักสูตรวิศวกรรมอาหาร ระดับบัณฑิตศึกษา (ป.โท / ป.เอก)

เว็บไซต์แบบ Static ไฟล์เดียว (`index.html`) พร้อมใช้งานบน **GitHub Pages**

## วิธีนำขึ้น GitHub Pages

1. เข้า https://github.com → กด **New repository**
   - ตั้งชื่อ เช่น `food-engineering-grad` → เลือก **Public** → กด **Create repository**
2. ในหน้า repository กด **Add file → Upload files**
   - ลากไฟล์ `index.html` และ `README.md` ไปวาง → กด **Commit changes**
3. ไปที่ **Settings → Pages**
   - Source: **Deploy from a branch**
   - Branch: **main** / folder: **/(root)** → กด **Save**
4. รอประมาณ 1–2 นาที เว็บจะออนไลน์ที่
   `https://<ชื่อผู้ใช้ GitHub>.github.io/food-engineering-grad/`

## การแก้ไขเนื้อหา

เปิด `index.html` แล้วเลื่อนไปที่ส่วน `<script>` — ข้อมูลทั้งหมดอยู่ในตัวแปรด้านบน:

| ตัวแปร | เนื้อหา |
|---|---|
| `OBJECTIVES` | วัตถุประสงค์ของหลักสูตร |
| `PLANS` | แผนการศึกษาและโครงสร้างหน่วยกิต |
| `COURSES`, `ELECTIVES`, `NONCREDIT` | รายวิชาแต่ละแผน |
| `PLOS` | ผลลัพธ์การเรียนรู้ (PLOs) |
| `HERO` | หัวเรื่องและตัวเลขสรุปของ ป.โท / ป.เอก |

- ข้อมูลติดต่อ (ที่อยู่ โทร อีเมล) อยู่ในส่วน `<footer>` — ค้นหาคำว่า `[ใส่`
- ส่วนปริญญาเอกอยู่ใน `<div id="phd">` — ปัจจุบันเป็นข้อความ "อยู่ระหว่างจัดเตรียมข้อมูล"
- สีหลักปรับได้ที่ `:root` ใน `<style>` (`--burgundy-600` = เบอร์กันดีหลัก)

แก้ไขบน GitHub ได้โดยตรง: เปิดไฟล์ → กดไอคอนดินสอ ✏️ → แก้ → **Commit changes** เว็บจะอัปเดตเองภายใน 1–2 นาที

ลิงก์ตรงไปหน้าปริญญาเอก: เติม `#phd` ท้าย URL
