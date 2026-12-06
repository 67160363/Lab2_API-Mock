# README_submission — Lab 02: My First Intelligent System Integration

ชื่อ-นามสกุล: โภคิน เกตุมะยูร · รหัสนักศึกษา: 67160363

## 1. วิธีติดตั้งและรัน
```bash
python3 -m venv .venv && source .venv/bin/activate     # Windows: py -m venv .venv ; .\.venv\Scripts\Activate.ps1
pip install -r 03_Starter_Code/requirements.txt
# Terminal 1: cd 04_Mock_Services && python schedule_service.py   (8001)
# Terminal 2: cd 04_Mock_Services && python room_service.py       (8002)
# Terminal 3: cd 03_Starter_Code && python main.py                (http://127.0.0.1:7860)  /  python -m pytest -v
```

## 2. สิ่งที่ทำสำเร็จ / ยังไม่สำเร็จ
- สำเร็จ: Task A (`api_clients.py`), Task B (`integration_controller.py`), Task C (`intent_router.py`, rule-based), Task E (แผนภาพ `Lab02_Architecture_67160363.png`)
- Task D: UI (`main.py`) มาให้ครบแล้ว — ต้องทดสอบผ่านเบราว์เซอร์และถ่ายภาพหน้าจอ (ดู `screenshots/`)
- ส่วนเสริม Gemini: ไม่ได้ทำ (ไม่บังคับ)

## 3. ผลการทดสอบ
`python -m pytest -v` บรรทัดสรุปสุดท้าย: **<วางผลจากเครื่องของคุณที่นี่>**

## 4. ลำดับการทำงานของคำถามข้อ 3
1. UI (`main.py`) ส่ง Student ID และคำถามไปที่ `answer()`; `route()` เรียก `route_intent()` ซึ่งตรวจกลุ่มคำ "เรียนเสร็จ/หลังเรียน/เลิกเรียน" + "ห้อง/ว่าง" ก่อน จึงได้ `integrated`
2. `handle_integrated()` เรียก `get_schedule()` (HTTP GET ไป Schedule Service :8001) ได้คาบเรียนของวันที่ 2026-12-02 (AI201 จบ 12:00, IT310 จบ 15:00)
3. `find_last_class_end()` เลือกเวลาเลิกที่ช้าที่สุด = 15:00 แล้ว `compute_search_interval()` ได้ช่วงค้นหา 15:00–17:00 (start + 2 ชม. ไม่เกิน 20:00 และต้องเหลือไม่น้อยกว่า 30 นาที)
4. `get_available_rooms()` (HTTP GET ไป Room Service :8002) ส่งช่วงเวลานั้นไป ได้ห้องว่าง 6 ห้อง
5. `format_rooms()` จัดข้อความรวมกับเวลาเลิกเรียน แล้วแสดงใน UI

## 5. คำตอบจากหัวข้อ 4
- (ก) Schedule Service (พอร์ต 8001) ให้ตารางเรียนของนักศึกษา รับ `student_id` (และ `date` ไม่บังคับ); Room Service (พอร์ต 8002) ให้รายการห้องว่าง รับ `date`, `start`, `end`
- (ข) ข้อ 3 ต้องรู้เวลาเลิกเรียนจาก Schedule Service ก่อน จึงจะรู้ช่วงเวลาที่ไปถาม Room Service ได้ และทั้งสองระบบไม่รู้จักกัน จึงต้องให้แอปของเราเป็นตัวเชื่อมผลของระบบแรกเป็นอินพุตของระบบที่สอง

## 6. ปัญหาที่เจอและวิธีแก้
- ช่วงเวลา half-open `[start, end)`: ห้องที่จองจบ 13:00 ยังว่างสำหรับช่วง 13:00–15:00 (TC10) ส่วนนี้ให้ Room Service ตัดสินเอง ฝั่งแอปไม่ต้องคำนวณซ้ำ
- ลำดับตรวจใน Router: ประโยคแบบ integrated มีคำว่า "เรียน" และ "ห้อง" เหมือน schedule/room จึงต้องตรวจ integrated ก่อนเสมอ
- เลิกเรียน 19:45 เหลือ 15 นาที (< 30) `compute_search_interval()` คืน `None` และตอบผู้ใช้ว่าค้นหาไม่ได้ ไม่เรียก Room Service
- <เพิ่มปัญหาที่คุณเจอจริงตอนรันบนเครื่องตัวเอง ถ้ามี>

## 7. ส่วนเสริม Gemini
ไม่ได้ทำ
