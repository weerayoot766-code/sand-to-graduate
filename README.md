# Sand To Graduate (แซนด์ ทู บัณฑิต)

แอปวางแผนอ่านหนังสือสอบอัตโนมัติ สำหรับนักศึกษามหาวิทยาลัยทุกคณะ
พัฒนาต่อจาก Sand To Pharmacist (v35) โดย ปรุงยาเภสัช

## วิธีขึ้น GitHub Pages
1. สร้าง repo ใหม่ชื่อ `sand-to-graduate` (Public)
2. อัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ไว้ชั้นนอกสุด (index.html, sw.js, manifest.webmanifest, news.json, ไอคอน 4 ไฟล์, icon.svg, .nojekyll)
3. Settings → Pages → Deploy from a branch → main / (root) → Save
4. เปิดที่ https://weerayoot766-code.github.io/sand-to-graduate/

## ข้อควรรู้สำหรับคนแก้โค้ด
- เก็บข้อมูลใน localStorage คีย์ `sand2grad-v1` (ห้ามเปลี่ยน · แยกจาก Sand To Pharmacist ที่ใช้ `tiw20-v2` เพราะอยู่โดเมนเดียวกัน)
- อัปเดตทุกครั้ง: เปลี่ยน `APP_VER` ใน index.html (ตอนนี้ `APP_VER='v2'`) และ `CACHE` ใน sw.js (ตอนนี้ `sand2grad-v2`) ให้ตรงกัน
- ตัวนับผู้ใช้ส่งไปที่เซิร์ฟเวอร์ kaowin-challenge ด้วย `app:'grad'` (ปิดได้ที่ `STATS_ON`)
- ข่าวและลิงก์แก้ได้ที่ news.json (items, links)
