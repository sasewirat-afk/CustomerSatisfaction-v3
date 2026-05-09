# UAT Checklist — Customer Satisfaction Evaluation System
**Project:** Masterpiece Crochet — Customer Satisfaction Kiosk + Dashboard
**Version:** 1.0
**Test Date:** 2026-05-09
**Tester Role:** QA Tester
**Scope:** `kiosk.html`, `dashboard_mockup.html`, localStorage persistence, Power Automate integration (offline queue)

---

## 1. Module: Kiosk — UI / Layout (KIOSK-UI)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-UI-01 | เปิดหน้า kiosk.html ครั้งแรก | แสดง gradient พื้นหลัง, brand "MASTERPIECE CROCHET", greeting, ปุ่ม rating 5 ระดับ ครบถ้วน | High |
| KIOSK-UI-02 | ตรวจ greeting แปรตามเวลา | < 12:00 = "Good Morning!", 12:00-16:59 = "Good Afternoon!", ≥ 17:00 = "Good Evening!" | Medium |
| KIOSK-UI-03 | ตรวจ rating cards 5 ใบ | มี emoji + label: Excellent (5), Very Good (4), Good (3), Poor (2), Very Poor (1) | High |
| KIOSK-UI-04 | ตรวจ status pill มุมขวาบน | แสดงสถานะออนไลน์/ออฟไลน์/queue | Medium |
| KIOSK-UI-05 | ปุ่ม Settings (⚙) มุมล่างซ้าย | คลิกได้ มี hover effect | High |
| KIOSK-UI-06 | Touchless bar | แสดงข้อความ "GO TOUCHLESS! แตะที่หน้าจอเพื่อเลือก" | Low |
| KIOSK-UI-07 | Footer cleanup notice | แสดงข้อความ "หน้าจอนี้ถูกทำความสะอาดเป็นประจำ" | Low |
| KIOSK-UI-08 | Responsive @ width ≤ 800px | ขนาดตัวอักษร / card ปรับเล็กลง ไม่ล้นจอ | Medium |

## 2. Module: Kiosk — Sale Admin Selector (KIOSK-SEL)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-SEL-01 | Default Admin list | dropdown แสดง คุณสมหญิง, คุณสมชาย, คุณวิรัตน์ (จาก default config) | High |
| KIOSK-SEL-02 | เลือกชื่อใน dropdown | ข้อความ "ทีม Sale Admin" ในประโยคหลัก เปลี่ยนเป็นชื่อที่เลือก | High |
| KIOSK-SEL-03 | กดปุ่ม rating ก่อนเลือกชื่อ | ขึ้น alert "กรุณาเลือกชื่อเจ้าหน้าที่ผู้ให้บริการก่อนค่ะ" และไม่ส่งข้อมูล | Critical |
| KIOSK-SEL-04 | Default admin ถูกตั้งไว้ใน Settings | dropdown auto-select ชื่อ default เมื่อโหลดหน้า | Medium |

## 3. Module: Kiosk — Rating Submission (KIOSK-RATE)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-RATE-01 | เลือกชื่อ + กด Excellent (😄) | แสดง Thank-you overlay + ข้อความ "ดีใจที่บริการของเราถูกใจคุณ! 💜" | Critical |
| KIOSK-RATE-02 | กด Very Good (😊) | Thank-you แสดงข้อความเชิงบวก (score ≥ 4) | High |
| KIOSK-RATE-03 | กด Good (😐) | Thank-you แสดง "ขอบคุณค่ะ เราจะพัฒนาให้ดียิ่งขึ้น" | High |
| KIOSK-RATE-04 | กด Poor (🙁) | Thank-you แสดง "ขออภัยในความไม่สะดวก..." | High |
| KIOSK-RATE-05 | กด Very Poor (😟) | Thank-you แสดง "ขออภัยในความไม่สะดวก..." | High |
| KIOSK-RATE-06 | Countdown 5 → 0 | นับถอยหลัง แล้วกลับสู่หน้าหลักอัตโนมัติ | High |
| KIOSK-RATE-07 | Reset form หลังส่งข้อมูล | ถ้าไม่มี default admin, dropdown reset เป็น "-- เลือกชื่อ --" | Medium |
| KIOSK-RATE-08 | Payload ที่ queue ใน localStorage | มี timestamp, desk, saleAdmin, score, rating, device | Critical |

## 4. Module: Kiosk — Settings & PIN (KIOSK-CFG)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-CFG-01 | คลิกปุ่ม ⚙ → ขึ้น PIN modal | แสดงช่องใส่ PIN | Critical |
| KIOSK-CFG-02 | ใส่ PIN ผิด | alert "PIN ไม่ถูกต้อง" + ช่องถูกเคลียร์ | Critical |
| KIOSK-CFG-03 | ใส่ PIN ถูก (1234) | เข้า Settings panel | Critical |
| KIOSK-CFG-04 | กด Ctrl+Shift+S | เปิด PIN modal (ทางลัด) | Medium |
| KIOSK-CFG-05 | คลิก brand 3 ครั้งเร็ว | เปิด PIN modal | Medium |
| KIOSK-CFG-06 | กด Esc | ปิด modal ที่เปิดอยู่ | Medium |
| KIOSK-CFG-07 | กด Enter ในช่อง PIN | trigger checkPin() | Medium |
| KIOSK-CFG-08 | บันทึก Admin list ว่าง | alert "กรุณาใส่รายชื่อ Sale Admin อย่างน้อย 1 ชื่อ" | High |
| KIOSK-CFG-09 | บันทึก config ใหม่ | persist ใน localStorage, dropdown รีเฟรชชื่อใหม่ | Critical |
| KIOSK-CFG-10 | เปลี่ยน PIN ใหม่ | PIN ใหม่ใช้ได้ในการเข้า Settings ครั้งถัดไป | High |
| KIOSK-CFG-11 | Reload หน้า | config ที่บันทึก persist ทั้งหมด | Critical |

## 5. Module: Kiosk — Network & Queue (KIOSK-NET)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-NET-01 | ไม่ได้ตั้ง webhook | status pill = "⚙ ยังไม่ตั้งค่า", ข้อมูล queue ไว้ใน localStorage | Critical |
| KIOSK-NET-02 | Webhook ตั้งไว้ + ออนไลน์ | ส่ง POST JSON ไปยัง URL ที่ตั้ง | Critical |
| KIOSK-NET-03 | Webhook ตั้งไว้ + ออฟไลน์ | queue ใน localStorage, status = "↻ ค้างส่ง N" | Critical |
| KIOSK-NET-04 | กลับมาออนไลน์ | flushQueue() ส่งข้อมูลที่ค้าง, status กลับเป็น "● Online" | High |
| KIOSK-NET-05 | Auto retry ทุก 30 วินาที | setInterval(flushQueue, 30000) ทำงาน | Medium |
| KIOSK-NET-06 | Webhook คืน HTTP 5xx | ข้อมูลกลับเข้า queue ไม่หาย | High |

## 6. Module: Kiosk — Security / Hardening (KIOSK-SEC)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| KIOSK-SEC-01 | คลิกขวาบนหน้า | context menu ถูก disable | Medium |
| KIOSK-SEC-02 | Pinch zoom (touch) | ถูก disable (gesturestart preventDefault) | Medium |
| KIOSK-SEC-03 | PIN เก็บใน localStorage | ⚠ ทราบความเสี่ยง: PIN เป็น plain text (kiosk environment) | Low |
| KIOSK-SEC-04 | XSS ผ่านชื่อ Admin | ใช้ textContent ไม่ใช่ innerHTML — ไม่ exploitable | High |

## 7. Module: Dashboard (DASH)

| ID | Test Case | Expected Result | Priority |
|----|-----------|-----------------|----------|
| DASH-01 | เปิด dashboard_mockup.html | โหลด Chart.js + render กราฟทั้งหมดไม่มี error | Critical |
| DASH-02 | Mockup banner | แสดงข้อความเตือนว่าเป็น mockup | Low |
| DASH-03 | KPI cards 4 ใบ | Total Responses, Avg Score, Satisfaction Rate, Negative Rate | High |
| DASH-04 | Trend chart | line chart 30 จุด | High |
| DASH-05 | Donut chart | 5 สี ตามระดับ rating | High |
| DASH-06 | Ranking table | 5 แถว, มี medal icon ที่ top 3 | High |
| DASH-07 | Heatmap chart | bar grouped chart 6 days × 9 hours | Medium |
| DASH-08 | Desk comparison chart | stacked horizontal bar 5 desks | Medium |
| DASH-09 | Filter UI | 4 filter chips (Date, Admin, Desk, Rating) — visual only ใน mockup | Low |
| DASH-10 | Console errors | ไม่มี JS error ใน console | High |

## 8. Acceptance Criteria สรุป

- ✅ Customer flow (เลือกชื่อ → กด rating → เห็น thanks → reset) ทำงานครบ
- ✅ Validation บล็อก rating ที่ไม่ได้เลือกชื่อ
- ✅ PIN-protected Settings (3 ทางเข้า: gear / shortcut / triple-click)
- ✅ Offline-first: ข้อมูลไม่หายเมื่อไม่มีเน็ต / webhook ไม่ตั้งค่า
- ✅ Settings persist ผ่าน reload
- ✅ Dashboard render กราฟครบ 4 ชิ้น ไม่มี error
- ✅ Responsive ใช้บน tablet kiosk ได้
