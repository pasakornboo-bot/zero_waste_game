# IPSR Zero Waste Challenge (`zero_waste_game`)

**Version:** `v1.0.0`

เกมแยกขยะท้าเวลาสำหรับกิจกรรม **IPSR Sustainability Day** (สถาบันวิจัยประชากรและสังคม มหาวิทยาลัยมหิดล)

## ฟีเจอร์หลัก (v1.0.0)
- คลังรายการขยะ 100 รายการ สุ่มไม่ซ้ำต่อเนื่องข้ามรอบ
- แยกขยะลง 4 ประเภท: อินทรีย์ (`ORGANIC`), รีไซเคิล (`RECYCLE`), ทั่วไป (`GENERAL`), อันตราย (`HAZARDOUS`)
- ระบบเวลา 60 วินาที, คอมโบสูงสุด `x10`, ทิปรักษ์โลก และตารางจัดอันดับ Top 5 (บันทึกใน `localStorage`)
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
