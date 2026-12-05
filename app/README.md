# Coach Dream · แอปลูกเทรนออนไลน์

หน้าแอปสำหรับลูกเทรนออนไลน์ เปิดจากริชเมนู LINE OA ของ Coach Dream Project
หน้าแอปอยู่บน GitHub Pages ส่วนข้อมูลทั้งหมดอยู่ใน Google Sheet ผ่าน Google Apps Script

## ไฟล์ใน repository

| ไฟล์ | ใช้ทำอะไร |
|---|---|
| `app/index.html` | หน้าแอป (หน้าหลัก · โปรแกรม · อาหาร · คลังท่า · ความคืบหน้า · เช็กอิน) |
| `app/manifest.webmanifest`, `app/icon-192.png`, `app/icon-512.png` | ไอคอนเมื่อลูกเทรนกด "เพิ่มไปยังหน้าจอหลัก" |
| `app/apps-script/Code.gs` | สคริปต์ใน Apps Script (webhook LINE + API ให้หน้าแอป) |
| `app/apps-script/App.html` | หน้าแอปสำรองบน Apps Script (ใช้เมื่อไม่ได้ตั้งลิงก์ GitHub Pages) |

ไม่มีข้อมูลลูกเทรน token หรือรหัสใด ๆ อยู่ใน repository นี้

## ติดตั้งครั้งแรก

1. **อัปโหลด:** ไฟล์แอปอยู่ในโฟลเดอร์ `app/` แยกจากเว็บไซต์หลัก (เว็บไซต์ไม่ถูกแก้)
   GitHub Pages เปิดอยู่แล้ว ลิงก์หน้าแอปคือ `https://pongsaton10081998-spec.github.io/coachdream/app/`
2. **อัปเดต Apps Script:** วาง `app/apps-script/Code.gs` แทนโค้ดเดิม แล้ว Deploy › Manage deployments › ✏️ › New version
3. **ตั้งลิงก์หน้าแอป:** ใน Sheet "Coach Dream LINE" กดเมนู Coach Dream LINE › **8) ตั้งลิงก์หน้าแอป (GitHub Pages)** แล้ววางลิงก์จากข้อ 1
4. **ทดสอบ:** ใน LINE กด "โปรแกรมวันนี้" แล้วกดปุ่มที่บอทส่งมา หน้าแอปจะเปิดจาก github.io

## ทำงานอย่างไร

- ปุ่มใน LINE ส่งลิงก์ `index.html?t=<token ของลูกเทรน>&v=<หน้า>&api=<ลิงก์ Apps Script>`
- หน้าแอปจำ token และลิงก์ระบบไว้ในเครื่อง ครั้งต่อไปเปิดจากไอคอนบนหน้าจอหลักได้เลย
- หน้าแอปส่งคำสั่งไปที่ Apps Script (`?api=1`) แล้ว Apps Script อ่าน/เขียน Google Sheet ของลูกเทรน
- ถ้าอยากกลับไปใช้หน้าแอปบน Apps Script: กดเมนู 8) แล้วเว้นช่องว่างกด OK

## อัปเดตแอป

- แก้หน้าแอป: แก้ `app/index.html` ใน GitHub แล้ว Commit (หน้าเว็บอัปเดตเองภายใน 1–2 นาที)
- แก้สคริปต์: แก้ใน Apps Script แล้ว Deploy เป็น New version และเก็บสำเนาไว้ที่ `app/apps-script/Code.gs`

---
Coach Dream Project · STRONGER • SMARTER • BETTER
