# Industry Template: Talking-Head Fast Cut (口播快剪)

Best for knowledge sharing, founder updates, commentary, reviews, tutorials, and educational shorts where **spoken clarity and idea density** drive viewer retention.

---

## 1. Deliverable Spec
- **Aspect Ratio**: `9:16` (`1080x1920`) for Douyin / TikTok / Reels / Shorts, or `16:9` (`1920x1080`) for YouTube / Bilibili.
- **FPS**: Match source (`30 fps` standard; `60 fps` only if source is 60 fps).
- **Typical Duration**: `30–90 s` (short-form) or `3–8 min` (long-form).
- **Loudness Target**: `-14 LUFS` (short-form / YouTube / Bilibili) or `-16 LUFS` (long-form lecture/podcast).

---

## 2. Structure & Pacing Breakdown

| Section | Window | Editorial Goal & Execution |
| :--- | :--- | :--- |
| **Hook (黄金前3秒)** | `0.0 – 3.0 s` | Open directly on the sharpest claim, counter-intuitive question, or promised outcome. Cut any "大家好，今天我们来聊…" filler unless explicitly requested. |
| **Setup / Problem** | `3.0 – 12.0 s` | Frame the pain point or stakes in 1–2 tight sentences. Introduce a crisp keyword card or chapter label. |
| **Core Points (干货主体)** | `12.0 – 80%` | Break into 2–4 structured beats. Refresh visual framing every **4–7 s** via B-roll cutaways, screen recordings, or subtle `1.10x–1.16x` punch-ins on key takeaways. |
| **Summary & CTA (收尾引导)** | Final `4–8 s` | Deliver one memorable one-liner takeaway + single CTA (follow / comment / link). Hold `500–800 ms` visual/audio tail before fade-out. |

---

## 3. Cut Grammar & Speech Editing Rules
- **Dead-Air & Stumble Removal**:
  - Trim silences longer than **`300–400 ms`** and obvious "uh/um/重录" retakes.
  - **Preserve `40–80 ms` of natural breath padding** before/after each sentence so the speaker still sounds human.
  - Apply **`15–30 ms` audio micro-fades** on every dialogue splice to eliminate clicks.
- **Handling Jump Cuts**:
  - Option A (**Subtle Punch-In**): Alternate `1.00x` and `1.12x–1.18x` centered on the speaker's eye-line (never exceed `1.8x`; keep eyes near the upper-third line).
  - Option B (**B-Roll / Visual Proof with L-Cut**): Keep the speaker's voice continuous while cutting to relevant B-roll, chart, or demo footage for `2–5 s`, then return cleanly on a new sentence.
- **Transitions**: **95%+ clean hard cuts.** Reserve transitions only for major chapter switches (e.g., a subtle `300 ms` cross-dissolve or clean 1-second chapter card).

---

## 4. Audio & Mixing Discipline
- **Dialogue First**: Voice is the hero. Target clear speech presence around `-14 LUFS` integrated.
- **BGM Ducking**: Optional understated background bed (lo-fi / minimal pulse) kept at **`-26` to `-32 dB`** under speech (barely felt, never competing). Ramp smoothly over `300 ms` at intro/outro.
- **SFX Restraint**: At most **1 subtle pop/tick** (`-18` to `-22 dB`) when a key point badge or chapter number enters—never spam cartoon whooshes on every subtitle word.

---

## 5. Visual Layout, Subtitles & Safe Zones
- **Landscape Source into `9:16`**:
  - If the speaker is framed wide in `16:9` and cropping to `9:16` would require `scale > 1.8x` or cut off hand gestures/visual aids, use the **3-Zone Framed Vertical Layout** (`scale: 1.0` center band, hook title above, subtitles below).
  - Only center-crop if `scale <= 1.8x`, source is 4K/high-res, and the speaker's face stays sharp and centered.
- **Typography**:
  - **1 neutral subtitle color** (`#FFFFFFFF`) + **at most 1 accent color** (e.g., warm amber `#FFD166FF` or brand accent) for 1–2 emphasized keywords per sentence.
  - Use a clean dark pill (`#000000A6`) or crisp thin stroke (`2–3 px`) so captions remain readable over bright shirts or backgrounds.
- **Safe-Zone Placement (`9:16`)**:
  - Top chapter/hook title: **below `12%`** from top edge, never touching the speaker's forehead.
  - Subtitles: **above `18%`** from bottom edge, **left of the rightmost `12%`**, max **1–2 lines** (`10–14` Chinese chars or `22–28` Latin chars per line).

---

## 6. Genre-Specific Anti-Patterns (Avoid)
- ❌ Chopping speech at `0 ms` with zero breath padding (creates exhausting "machine-gun" cadence).
- ❌ Word-by-word bouncing rainbow karaoke subtitles that distract from the speaker's face.
- ❌ Over-zooming a 1080p horizontal talking-head (`3.16x`) to fill `9:16`, turning the speaker into soft, pixelated mush.
- ❌ Loud upbeat BGM drowning out explanations.

---

## 7. Edit Script Skeleton & Checkpoints

| # | Timeline `[start, end)` ms | Asset | Source `in` ms | Framing | Beat / Purpose | Transition |
|---|---|---|---|---|---|---|
| 1 | `0 – 2800` | `a_cam.mp4` | `5400` | `1.0x` (or 3-Zone) | Hook claim + top headline (`ease_out`) | Hard cut |
| 2 | `2800 – 9500` | `a_cam.mp4` | `8600` | `1.12x` punch-in | Problem setup (breath-padded trim) | Hard cut |
| 3 | `9500 – 14500` | `b_roll_1.mp4` | `1000` | `1.0x` (`has_audio: false`) | Visual proof (L-cut over `a_cam` voice) | Hard cut |
| 4 | `14500 – 22000` | `a_cam.mp4` | `19200` | `1.0x` | Key takeaway + 1 accent keyword callout | Hard cut |
| 5 | `22000 – 26000` | `a_cam.mp4` | `27500` | `1.12x` | Closing line + CTA badge + `500 ms` tail | Fade out |

**Step 6 Checkpoints**:
1. `1200 ms` — Opening hook headline clearance vs. forehead & top `12%` safe zone.
2. `11000 ms` — B-roll cutaway framing & subtitle contrast over new background.
3. Longest subtitle timestamp — Verify 1–2 line wrap, no right-edge UI collision, no face overlap.
4. `25200 ms` — Closing CTA legibility and audio fade smoothness.
