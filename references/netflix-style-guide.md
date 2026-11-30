# Paul Kimmy — Netflix-Style Documentary Style Guide

## 1. Visual Grammar (Always)
- **Dark Cinematic World:** Continuous camera over a deep obsidian/charcoal canvas (`#0D0F12` / BGR `(18, 15, 13)`) with soft radial spotlight falloff and subtle vignette.
- **Controlled Accent Palette:**
  - **Netflix Crimson (`#E50914`):** Target locks, redacted bars, warning stamps, chapter dividers, and critical highlights.
  - **Forensic Cyan (`#38BDF8`):** Digital timelines, cyber/AI data callouts, chat timestamps, and satellite/map telemetry.
- **Cinematic Letterbox (`2.39:1`):** Smoothly animate top/bottom black bars (138 px each at 1080p) during the Cold Open, dramatic twists, and CCTV inserts; open back to full `16:9` when inspecting documents or maps.
- **Depth & Glassmorphism:** Cards sit at shallow angles (`±1°–5°`) with soft dark drop shadows and thin `#2A303C` borders. Lower thirds use semi-transparent frosted dark panels (`rgba(15, 18, 24, 0.82)`) with a crisp `4px` crimson left accent bar.

## 2. Beat Recipes
- **COLD_OPEN:** Letterbox `2.39:1`, slow push-in on key visual, stark quote or question, sub-bass riser → hard cut to **TITLE_SLAM** (`TITLE` in bold uppercase + sub-bass boom).
- **CHAPTER_CARD:** Full-screen dark fade (`0.6s`), `CHAPTER 01` in tracked mono/sans crimson, chapter title in bold white, thin horizontal rule expanding from center.
- **LOWER_THIRD:** Slides in from left with `ease_out`, holds `4.5s`, displays `NAME` (bold white) + `ROLE / CONTEXT` (muted gray/cyan).
- **CHAT_POPUP:** iMessage/social-style dark/blue bubbles popping in sequentially synced to voiceover quotes, with subtle UI click SFX.
- **REDACTED_REVEAL:** Typed intelligence/corporate document with black redaction bars; key phrases either highlight in crimson/amber or un-redact on the spoken trigger word.
- **GLOW_MAP:** Dark desaturated map with glowing cyan/crimson route arcs, pulsing location rings, and clean coordinate tags.
- **CCTV_INSERT:** Surveillance/bodycam reconstruction (`● REC`, live `HH:MM:SS:FF` timecode, subtle scanlines, vignette, chromatic edge) for unphotographed turning points.
- **FINALE_EPILOGUE:** Pull back across the evidence network, fade to black with a final thesis statement or unanswered question.

## 3. Category Surface Presets
| Category | Primary Accent | Map / BG Mood | Signature Insert |
|---|---|---|---|
| Recent News & Investigations | Crimson `#E50914` + Cyan `#38BDF8` | Dark slate + newsroom glass | Breaking headline + Chat/Social pop-ups |
| True Crime & Mysteries | Crimson `#E50914` | Midnight obsidian + forensic grid | CCTV/Bodycam HUD + Redacted police report |
| Corporate & Financial Scandals | Amber `#F59E0B` + Crimson `#E50914` | Deep charcoal + ticker grid | Leaked email/Slack pop-up + Stock/Metric drop |
| Historical Documentaries | Warm Gold `#D4AF37` + Crimson `#E50914` | Sepia-dark archival slate | Archival dossier + Glowing campaign map |

## 4. Bilingual Typography (TH + EN)
- **Headline / Display:** Bold geometric/grotesque sans (e.g., `Noto Sans Thai Bold` / `Sukhumvit Set` / `Arial Bold` / `DejaVu Sans Bold`).
- **Mono / Telemetry / Timestamps:** `Ayuthaya` / `FreeMono Bold` / `Courier New Bold` / `DejaVu Sans Mono`.
- Always test Thai tone marks and vowels (`ิ ี ึ ื ุ ู ่ ้ ๊ ๋ ์`) in contact-sheet stills before full rendering to ensure zero clipping or box glyphs.
