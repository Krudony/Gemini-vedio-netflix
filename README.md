# Netflix-Style Documentary Pipeline by Paul Kimmy

Skill สำหรับสร้างวิดีโอสารคดีสไตล์ Netflix ความละเอียด **1080p (30 fps)** ด้วยโค้ด Python + FFmpeg แบบครบวงจร — ตั้งแต่คิดหัวข้อ, เขียนสคริปต์เสียงพากย์, ไปจนถึงการเรนเดอร์วิดีโอและมิกซ์เสียงมาตรฐาน YouTube (`-14 LUFS`)

> **By YouTube Channel: Paul Kimmy** | License: MIT

---

## จุดเด่นของ Skill นี้
- **รองรับ 2 สัดส่วน:** `16:9` (YouTube แนวนอน `1920x1080` พร้อมแถบ Letterbox `2.39:1`) และ `9:16` (YouTube Shorts / Reels / TikTok `1080x1920`)
- **รองรับ 2 ภาษา (`TH` / `EN`):** เลือกภาษาของเสียงพากย์ และภาษาของข้อความบนภาพแยกกันได้ (ไทยล้วน, อังกฤษล้วน, หรือสองภาษา)
- **ฝังฟอนต์ไทย `Kanit` มาในตัว:** แสดงผลภาษาไทยคมชัด ไม่มีสี่เหลี่ยม (`□`)
- **4 หมวดหมู่หลัก:**
  1. ข่าวเด่นล่าสุด (Recent News & Investigations)
  2. คดีอาชญากรรม / ปริศนา (True Crime & Mysteries)
  3. ธุรกิจฉาว / การเงิน (Corporate & Financial Scandals)
  4. สารคดีประวัติศาสตร์ (Historical Documentaries)
- **Cinema Sound Design ในตัว:** สังเคราะห์เสียง Sub-bass boom, Riser, Analog tension pad, Chat ping, และ CCTV static ด้วย Python (`sound_bed.py`) โดยไม่ต้องดาวน์โหลดเสียงจากภายนอก

---

## ตัวอย่างภาพจากเอนจิน

### 16:9 Landscape (4 Themes)
![16:9 Preview](assets/previews/preview_16x9.jpg)

### 9:16 Vertical (Shorts / Reels)
![9:16 Preview](assets/previews/preview_9x16.jpg)

---

## วิธีใช้งาน (สำหรับผู้ชม)

1. **ดาวน์โหลด Skill:** โหลดไฟล์ `.zip` จากหน้า **Releases** (หรือกด `Code -> Download ZIP`)
2. **อัปโหลดเข้า AI Agent:** นำไฟล์ `.zip` แนบเข้า Gemini Task / Antigravity / AI Agent ที่รองรับ Python + FFmpeg แล้วพิมพ์ว่า:
   > *"ใช้ skill นี้ทำสารคดี"* หรือ *"use this skill"*
3. **ทำตาม 4 ขั้นตอน:**
   - **Stage 1:** เลือกสัดส่วน (`16:9` / `9:16`), ภาษาพากย์, ภาษาข้อความบนภาพ, และหัวข้อเรื่อง
   - **Stage 2:** เลือกความยาววิดีโอ (60 วินาที – 20 นาที)
   - **Stage 3:** รับสคริปต์ Voice Over แบบคลีน + ไอเดียชื่อคลิป/ปก แล้วอัปโหลดไฟล์เสียงพากย์ (`.mp3` / `.wav`) กลับเข้าไป
   - **Stage 4:** ระบบจะเรนเดอร์ภาพ 1080p พร้อมซาวด์ประกอบและส่งมอบไฟล์ `.mp4` ให้ทันที

---

## โครงสร้างไฟล์
- `SKILL.md` — คู่มือหลักและ Workflow 4 ขั้นตอน
- `references/` — คู่มือสไตล์ (`netflix-style-guide.md`) และคู่มือเอนจิน (`engine-guide.md`)
- `scripts/` — `netflix_engine.py`, `cctv_engine.py`, `align_timing.py`, `sound_bed.py`, `splice.sh`, `mix_and_mux.sh`
- `assets/fonts/` — ฟอนต์ `Kanit-Bold.ttf` และ `Kanit-Regular.ttf`
- `LICENSE` — MIT License (Paul Kimmy)
