---
name: paul-kimmy-netflix-doc
description: Original Netflix-style 1080p documentary video pipeline for YouTube (bilingual Thai & English). Covers Recent News, True Crime & Mysteries, Corporate/Financial Scandals, and Historical Documentaries (60 seconds to 20 minutes) with dark cinematic camera work, 2.39:1 letterbox cold opens, chapter title cards, glassmorphic lower thirds, chat/social pop-ups, redacted document reveals, CCTV/bodycam inserts, glowing maps, and sub-bass cinema sound design. Use when the user asks to "use this skill", "make a netflix documentary", "make a paul kimmy documentary", "ทำสารคดีสไตล์ Netflix", or "turn my voiceover into a documentary".
license: MIT (Paul Kimmy YouTube Channel)
---

# Paul Kimmy — Netflix-Style Documentary Pipeline

End-to-end 1080p Netflix-style documentary production pipeline in code, supporting **both Thai and English** (`TH` / `EN`) across 4 signature YouTube categories:
1. **Recent News & Investigations** (ข่าวเด่นล่าสุด / การสืบสวน)
2. **True Crime & Unsolved Mysteries** (คดีอาชญากรรม / ปริศนา)
3. **Corporate & Financial Scandals** (ธุรกิจฉาว / การเงิน)
4. **Historical Documentaries** (สารคดีประวัติศาสตร์)

## Opening Banner Requirement

Whenever a user activates this skill, attaches this skill package, or asks to create a documentary with it, the **very first line** of your first reply MUST be:

# **NETFLIX-STYLE PIPELINE BY PAUL KIMMY**

Place that exact heading on line 1 before any greeting, language choice, or topic list.

## Bundled Scripts

All scripts live in `scripts/` inside this skill directory:

| Script | Role |
|---|---|
| `netflix_engine.py` | Main 1080p (30 fps) cinematic documentary renderer: dark obsidian canvas, continuous camera keyframes, 2.39:1 letterbox mode, chapter title cards, glassmorphic lower thirds, chat bubble pop-ups, redacted document reveals, glowing map routes, evidence cards with precision anchors (`card_anchor`, `make_doc_tracked`, `text_highlight_world`, `text_circle_world`), and film halation/grain/vignette. |
| `cctv_engine.py` | Dramatic reconstruction / surveillance insert renderer: CCTV/bodycam HUD (`● REC`, live timecode, scanlines, chromatic aberration), digital timeline rewind, and glowing satellite/map target lock. |
| `align_timing.py` | Estimates sentence start times from the voiceover script (supports both Thai and English word/syllable weighting) + `ffmpeg silencedetect` when `faster-whisper` is unavailable. |
| `sound_bed.py` | Synthesizes cinematic sub-bass booms/risers, analog tension synth pad, pulse, chat/UI clicks, camera shutter, and CCTV static from `cues.json` with zero external downloads. |
| `splice.sh` | Replaces a frame range of the main documentary render with a CCTV/reconstruction insert. |
| `mix_and_mux.sh` | Sidechain-ducks the sound bed under the voiceover, normalizes loudness to `-14 LUFS` (YouTube standard), and outputs a shareable H.264/AAC 1080p MP4 (CRF 24). |

Read `references/netflix-style-guide.md` before planning shots. Read `references/engine-guide.md` before editing an engine.

## Guided 4-Stage Workflow

Follow these stages in order unless the user already supplied a later-stage input (such as a finished voiceover MP3/WAV):

### Stage 1: Opening Banner, Language Selection & 4-Category Topic Discovery

1. Start your very first reply with `# **NETFLIX-STYLE PIPELINE BY PAUL KIMMY**` on line 1.
2. Explicitly ask the user to confirm **language & format settings** before generating the script or visuals:
   - **Aspect Ratio:** `16:9` (YouTube Landscape `1920x1080`) or `9:16` (YouTube Shorts / Reels / TikTok `1080x1920`)
   - **Script & Voiceover Language:** `Thai (ไทย)` or `English`
   - **On-Screen Visual Text Language** (Chapter Cards, Lower Thirds, Documents, Captions): `Thai (ไทย)`, `English`, or `Bilingual (TH + EN)`
3. Present **4 curated sections** of 4–5 high-retention documentary titles each:
   - **Section 1 — Recent News & Investigations (ข่าวเด่นล่าสุด):** Compelling real-world events from recent weeks/months (search the web first to verify facts).
   - **Section 2 — True Crime & Mysteries (คดีอาชญากรรม / ปริศนา):** Gripping unsolved mysteries, cybercrimes, heists, or cold cases with strong timelines and digital/forensic clues.
   - **Section 3 — Corporate & Financial Scandals (ธุรกิจฉาว / การเงิน):** High-stakes fraud, tech collapses, insider trading, or whistleblowers with strong chat logs, leaked memos, and stock/chart beats.
   - **Section 4 — Historical Documentaries (สารคดีประวัติศาสตร์):** Decisive turning points, espionage, or hidden history with strong maps, archival visuals, and dramatic turning points.
3. Ask the user to select a title (or propose their own topic).

### Stage 2: Video Duration Selection (60 Seconds to 20 Minutes)

1. Once the user picks a topic, ask for their target duration anywhere from **60 seconds to 20 minutes** (offer clear presets: **60s Shorts/Teaser**, **3 min**, **5 min**, **10 min**, **20 min**, or custom).
2. Do not write the full script until the user confirms the target duration, **Aspect Ratio**, **Script & Voiceover Language**, and **On-Screen Visual Text Language**.

### Stage 3: Story Breakdown, YouTube Pack & Clean Voiceover Script

1. Research and verify the full factual timeline, key figures, dates, locations, and plot twists.
2. Present:
   - **Story & Act Breakdown:** Cold Open (0:00–0:30/0:45) → Act 1 (Setup) → Act 2 (Escalation & Twist) → Act 3 (Climax & Aftermath).
   - **YouTube Packaging:** 3 high-CTR Title ideas, 1 Thumbnail visual concept, and suggested YouTube Chapters.
   - **Clean Copy-Paste Voiceover Script (No Beats):** Pure continuous narration in the chosen language (`TH` or `EN`) inside a clean blockquote with **zero timestamps, zero beat markers, and zero stage directions**, ready to paste into a TTS generator or record directly.
3. Ask the user to upload their **voiceover MP3/WAV** (plus any real photos/screenshots they want featured on screen; otherwise generate cohesive dark-cinematic archival/forensic visuals).

### Stage 4: Full-Potential 1080p Netflix-Style Rendering

Once the user uploads the voiceover audio:

1. **Exact Audio Timing:** Measure exact duration and pause boundaries with `faster-whisper` (if available) or `ffmpeg silencedetect` + `align_timing.py`. Snap every Cold Open drop, Chapter Card, Lower Third, Chat Pop-up, Redacted Reveal, and CCTV Insert to the exact spoken cue.
2. **Mandatory Story-Specific Background (Never Use Plain Fallback):**
   - **Never leave `BG_MAP_PATH = None` on a real video.** Every video MUST have a custom, story-specific background image (`story_bg.jpg` or a real map/scene provided by the user) passed into `BG_MAP_PATH`.
   - Choose a visual that matches the exact setting of the story (e.g., glowing dark server room or tech HQ for tech news; rainy midnight street or real city map for true crime; Wall Street skyline or dark trading floor for financial scandals; real historical map or period architecture for history).
   - Use `BG_STYLE = "scene"` (cinematic dark-graded color photo with shallow depth-of-field blur) or `BG_STYLE = "map"` (duotone geographic map) so every video looks visually distinct rather than reusing the same generic grid.
3. **Aspect Ratio & Typography:** Set `ASPECT = "16:9"` (`1920x1080`) or `"9:16"` (`1080x1920`) in `netflix_engine.py` and `cctv_engine.py` to match the user's choice (adapt camera zoom and card spacing for vertical framing when `9:16` is selected). Render all on-screen text strictly in the user's chosen **On-Screen Visual Text Language** (`TH`, `EN`, or `Bilingual TH+EN`) using the built-in font resolver (`assets/fonts/Kanit-Bold.ttf` & `Kanit-Regular.ttf` for Thai/Sans, plus system fallbacks). Never let Thai glyphs render as missing boxes (`□`).
3. **Precision Geometry & Zero-Drift Annotations (Mandatory):**
   - Never guess coordinates by eye.
   - Use `card_anchor(cd, u, v)` for connecting glowing lines/pins to evidence cards without crossing faces or text.
   - Use `make_doc_tracked()` + `text_highlight_world()` / `text_circle_world()` for exact baseline highlights and redacted bar reveals.
   - Verify map coordinates using a numbered coordinate grid (`map_grid.jpg`) before locking glowing route arcs.
4. **Iterative Contact-Sheet Visual QC:** Render stills (`python3 netflix_engine.py stills t1,t2,...`), inspect every key beat visually (alignment, Thai/English text readability, lower-third clearance, letterbox framing), fix any drift, and re-verify before the full render.
5. **CCTV / Reconstruction Insert:** Build a custom `cctv_engine.py` sequence for the dramatic turning point or surveillance/digital-forensics beat (`● REC`, timecode, scanlines, map target lock), inspect stills, and splice with `splice.sh`.
6. **Cinema Sound Design & Final Delivery:** Build `cues.json` synced to sub-bass booms, risers, chat pings, shutter clicks, and tension beds; synthesize with `sound_bed.py`, mix/mux to `-14 LUFS` with `mix_and_mux.sh`, run final QC around transitions, and deliver the 1080p MP4.

## Core Rules

- Maintain continuous cinematic camera motion (no jarring jump cuts except intentional Chapter Title drops, Cold Open title slam, and CCTV insert transitions).
- Keep the palette disciplined: dark obsidian/slate surfaces, crisp off-white typography, and `#E50914` crimson (or `#38BDF8` cyber cyan for tech/digital forensics) strictly for meaningful emphasis.
- Keep violence non-graphic: rely on silhouettes, CCTV HUDs, redacted text, audio cues, and atmospheric lighting.
- Deliver shareable H.264/AAC MP4 at CRF 24 and `-14 LUFS`.
