# IPSR Zero Waste Challenge (`zero_waste_game`)

**Version:** `v1.0.1`

เกมแยกขยะท้าเวลาสำหรับกิจกรรม **IPSR Sustainability Day** (สถาบันวิจัยประชากรและสังคม มหาวิทยาลัยมหิดล)

## ฟีเจอร์หลัก (v1.0.1)
- คลังรายการขยะ 100 รายการ สุ่มไม่ซ้ำต่อเนื่องข้ามรอบ
- แยกขยะลง 4 ประเภท: อินทรีย์ (`ORGANIC`), รีไซเคิล (`RECYCLE`), ทั่วไป (`GENERAL`), อันตราย (`HAZARDOUS`)
- เมนูตั้งค่า (**Settings**):
  - ตั้งเวลาเล่นต่อรอบได้ (30 / 45 / 60 / 90 / 120 วินาที หรือกำหนดเอง 10–300 วินาที)
  - ตั้งระยะเวลาเก็บสถิติจัดอันดับได้ (ถาวร / 1 / 3 / 7 / 14 / 30 วัน หรือกำหนดเอง 0–365 วัน) พร้อมลบรายการหมดอายุอัตโนมัติ
  - ตั้งค่าหักเวลาเมื่อตอบผิด (0 / 1 / 2 / 3 / 5 วินาที)
  - เลือกจำนวนอันดับที่เก็บ/แสดง (`TOP 5` / `TOP 10`) พร้อมปุ่มล้างสถิติและคืนค่าเริ่มต้น
- คอมโบสูงสุด `x10`, ทิปรักษ์โลก และตารางจัดอันดับ (บันทึกใน `localStorage`)
- รองรับทั้งหน้าจอแนวตั้งและแนวนอน (Responsive layout)
- Artwork โลโก้สถาบันฯ, IPSR Sustainability Day และแยกขยะท้าเวลา (PNG พื้นหลังโปร่งใส)

## ไฟล์ในโปรเจกต์
- `index.html` — ตัวเกมหลัก (HTML + Tailwind CSS CDN + Inline SVG + JavaScript)
- `logo-internal.png` — โลโก้มหาวิทยาลัยมหิดล สถาบันวิจัยประชากรและสังคม
- `logo-sustainability-day.png` — โลโก้ IPSR Sustainability Day
- `logo-zero-waste-title.png` — โลโก้หัวข้อเกม แยกขยะท้าเวลา IPSR Zero Waste Challenge
- `firebase.json` / `.firebaserc` — การตั้งค่า Firebase Hosting (`ipsr-zero-waste-game`)

## การรันทดสอบในเครื่อง (Local)
```bash
python -m http.server 8080 --bind 127.0.0.1
```
จากนั้นเปิด `http://127.0.0.1:8080/`
