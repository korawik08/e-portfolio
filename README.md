# E-Portfolio | Korawik Dittawiboon

เว็บไซต์แฟ้มสะสมผลงานของกรวิก ดิษฐวิบูลย์ จัดทำด้วย HTML, CSS และ JavaScript และเผยแพร่ผ่าน GitHub Pages

## ไฟล์ภายใน Repository

- `index.html` — เว็บไซต์ E-Portfolio (รวม CSS, JavaScript และรูปภาพไว้ในไฟล์เดียว)
- `CODE.xml` — ตัวอย่างโปรแกรม Blockly XML จาก KidBright สำหรับอ่านค่าจาก Analog Pin 32 ส่งข้อมูลไปยัง IoT Feed F1 และสั่งงาน USB Switch

## วิธีเปิดเว็บไซต์ด้วย GitHub Pages

1. สร้าง Repository แบบ Public บน GitHub
2. อัปโหลด `index.html`, `CODE.xml` และ `README.md` ไว้ที่ Root ของ Repository
3. เปิด Settings → Pages
4. ในส่วน Build and deployment เลือก Deploy from a branch
5. เลือก Branch `main` และ Folder `/ (root)` จากนั้นกด Save
6. รอ GitHub Pages เผยแพร่เว็บไซต์ แล้วเปิด URL ที่ GitHub แสดง

## การทดสอบก่อนส่งงาน

- เปิดเว็บไซต์จาก URL ของ GitHub Pages
- ตรวจสอบเมนูนำทางทุกส่วน
- ตรวจสอบว่ารูปภาพแสดงครบทั้งบนคอมพิวเตอร์และโทรศัพท์
- กดปุ่มดาวน์โหลด `CODE.xml` และตรวจสอบว่าไฟล์ดาวน์โหลดได้
- ตรวจสอบว่า Repository เป็น Public และมี README.md

## หมายเหตุเกี่ยวกับไฟล์โปรแกรม

ไฟล์ `CODE.xml` เป็นโปรแกรม Blockly XML ที่ได้รับมา โค้ดที่เห็นมีการอ่านค่า Analog Pin 32 เปรียบเทียบกับ 4095 ควบคุม USB Switch และส่งค่าไปยัง IoT Feed F1 โดยใช้ชื่อข้อมูลว่า “ความชื้น” ควรทดสอบกับอุปกรณ์จริงก่อนสรุปผลการทำงานของระบบ
