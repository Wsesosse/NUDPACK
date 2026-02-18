# สรุปการแก้ไข — 18 กุมภาพันธ์ 2569

## ปัญหาที่ 1: ลงทะเบียนพัสดุข้าม session ไม่ได้

**อาการ:** เมื่อจอง 2+ sections (เช่น จอง 1-50 กับ 51-100 สำหรับพัสดุ 60 ชิ้น)
พอสแกนพัสดุจนเต็ม section แรก ระบบแสดง error "ยังไม่มีคิวที่จองไว้" แทนที่จะข้ามไป section ถัดไป

**สาเหตุ:**
1. Client (`client.html`) ส่ง `section_id` ตัวแรกเสมอ (`selectedSections[0]`)
2. Server (`api.py`) query เฉพาะ section ที่ส่งมา ไม่ fallback ไปหา section อื่น

**ไฟล์ที่แก้:**

### `server/app/api.py` — ฟังก์ชัน `create_parcel()`
- เพิ่ม `carrier_id` filter เพื่อป้องกันใช้ reservation ของ carrier อื่น
- เพิ่ม fallback query: ถ้า section ที่ client ส่งมาไม่มี reservation ว่าง → หา section อื่นของ carrier คนเดียวกันโดยอัตโนมัติ
- เพิ่ม auto-advance on overflow: เมื่อ `next_queue > end_seq` (section เต็ม) → mark "หมดแล้ว" แล้วหา section ถัดไป แทนที่จะ error ทันที

### `client/static/client.html` — ฟังก์ชัน `handleScan()`
- เปลี่ยน `addPreview()` จากใช้ `selectedSections[0]` เป็น `data.section_id` จาก server response
  เพื่อแสดง section ที่ถูกต้อง (กรณี server fallback ไป section อื่น)

---

## ปัญหาที่ 2: ไม่จำกัดจำนวนพัสดุที่สแกนได้

**อาการ:** กรอกจำนวนพัสดุ 60 ชิ้น แต่ยังสแกนเพิ่มได้เรื่อยๆ ไม่มีการจำกัด

**ไฟล์ที่แก้:**

### `client/static/client.html` — ฟังก์ชัน `handleScan()`
- เพิ่มเช็ค `preview.length >= parcelAmount` ก่อนสแกน
- ถ้าครบจำนวนแล้วจะแสดง alert "กรอกครบ X ชิ้นแล้ว" และไม่ให้สแกนเพิ่ม
