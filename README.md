# AI KICKSTARTER 3 — Hamster Hub

หน้าเว็บค่าย AI KICKSTARTER 3 สไตล์ paper collage / zine (ขาวดำ halftone + กระดาษฉีกสีส้ม + เทปกาว + ปากกาลูกลื่นสีน้ำเงิน)

- ไฟล์เดียว `index.html` (HTML/CSS/JS ล้วน ไม่ต้อง build ไม่มี library)
- `img/c/` ภาพ collage ที่เจนด้วย AI (ตัดพื้นหลังแล้ว) + ภาพ 3 วัน + texture กระดาษ

## Motion ในหน้า และ ref ที่ใช้

| ส่วน | ท่า | ref |
|---|---|---|
| Hero | ริบบิ้นสีส้มตามเมาส์ ตัวหนังสือในริบบิ้นกลับสี (บนมือถือวิ่งเอง) | SLICK |
| Hero | ภาพ collage เอียงตามเมาส์แบบมีชั้นลึก | 3D mouse object |
| Hero | ตัวอักษรตัดแปะ AI KICKSTARTER 3 หล่นลงแบบ stop-motion | paper text effect, paper cut-out |
| Hero → VS | ฉีกกระดาษหน้าเดิมขึ้นไปตามการเลื่อน เห็นขอบเยื่อกระดาษ แล้วแถบหัวข้อเลื่อนขึ้นมา | Niccolò Miranda torn page |
| VS → AI ทำอะไรได้ | รูฉีกกระดาษหลายชั้น ส้ม/น้ำเงิน/ครีม ขยายเต็มจอ | paper rip hole zoom |
| สายเว็บ/เกม | ภาพตั้งขึ้นแบบหนังสือป๊อปอัป | pop-up castle |
| 3 วัน | รูปโพลารอยด์ลากเล่นได้ | paper archive desk |
| สมัคร | มือเชิดหุ่นดึงปุ่มตามเมาส์ | let's collaborate button |

ปิดการเคลื่อนไหวทั้งหมดเมื่อเครื่องตั้งค่า prefers-reduced-motion

## ใส่คลิปเปรียบเทียบ

ในส่วน "ไม่ใช้ AI vs ใช้ AI" แต่ละกรอบมี `data-video=""` ใส่พาธไฟล์ได้เลย เช่น

```html
<div class="slot" data-video="vid/nsc-2025.mp4">
```

รองรับ `.mp4`, `.webm` (เล่นวนแบบปิดเสียง) และไฟล์ภาพ

## ข้อมูลที่ยังรอทีมยืนยัน

ค่าสมัคร ลิงก์สมัคร ตารางเวลาละเอียด และคลิปเปรียบเทียบ
