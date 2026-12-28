# Industry Template: 9:16 Vertical Reel / Montage (9:16 竖屏混剪)

Best for Douyin / TikTok / Instagram Reels / YouTube Shorts highlight reels, music-driven montages, event recaps, travel bursts, and mixed-aspect clips where **immediate visual hook and musical rhythm** drive completion rate.

---

## 1. Deliverable Spec
- **Aspect Ratio**: `9:16` (`1080x1920`).
- **FPS**: `30 fps` or `60 fps` (match dominant source FPS; prefer `30 fps` when mixing 24/30 fps sources).
- **Typical Duration**: `12–45 s` (sweet spot: `15–30 s`).
- **Loudness Target**: `-14 LUFS` (True Peak `<= -1.0 dBTP`).

---

## 2. Structure & Pacing Breakdown

| Section | Window | Shot Rhythm | Editorial Goal |
| :--- | :--- | :--- | :--- |
| **Visual Hook (开场爆点)** | `0.0 – 2.0 s` | `1` hero shot (`1.5–2.0 s`) | Lead with the single most striking motion, reveal, or contrast. Pair with a concise 3–7 word hook title that fades out cleanly *before* the beat drop. |
| **Build-Up (铺垫蓄力)** | `2.0 – 7.0 s` | `1.2–2.0 s` / shot | Establish setting, subject, or energy rising toward the musical drop. Alternate Wide → Medium → Close-up. |
| **Beat-Drop Montage (高潮卡点)** | `7.0 – 85%` | `0.6–1.4 s` / shot | Cut **`0–50 ms` ahead** of primary beats/transients. Match visual motion direction across cuts when possible. Never cut faster than `0.45 s` unless purely rhythmic flashes. |
| **Resolve / Loop / CTA (收尾)** | Final `2.5–4.0 s` | `1` settling shot (`2.5–4.0 s`) | Let the final hero frame breathe on the resolving chord. Optional clean end title or seamless audio/visual loop back to frame 0. |

---

## 3. Framing Mixed-Aspect Footage (Strict `<= 1.8x` Rule)
Vertical reels frequently receive `16:9` or `2.35:1` source clips. **Never force-fill wide footage with `3x–4x` zoom**:
- **Native `9:16` clips**: Full bleed (`scale: 1.0`).
- **`4:3` or `1:1` clips**: Moderate center-crop allowed **only** if required `scale <= 1.8x` and visual inspection confirms sharp subject framing.
- **`16:9` or `2.35:1` clips (Default = 3-Zone Framed Vertical Layout)**:
  - **Layer 0 (Optional Backdrop)**: Softly scaled dark backdrop copy (`opacity: 0.25–0.35`) so the canvas feels intentional rather than raw black bars.
  - **Layer 1 (Hero Shot)**: Full uncropped landscape clip centered at `scale: 1.0`, `x: 0.0`, `y: 0.0`.
  - **Upper Band (`12%–26%` from top)**: Crisp title / topic tag.
  - **Lower Band (`68%–82%` from top)**: Short punchy captions / lyrics / beat labels, safely above the bottom `16%–20%` UI chrome.

---

## 4. Cut Grammar & Effect Restraint
- **Hard Cuts on Beat**: 80–90% of cuts should be clean hard cuts timed to musical transients.
- **Speed Ramps (Optional & Purposeful)**: Use smooth `0.5x` slow-motion on high-FPS (`60/120 fps`) hero action moments, or `1.5x–2.0x` on walking/establishing motion—never use `0.5x` on choppy 24 fps footage without intent.
- **Transitions**: At most **1–2 signature transitions** (e.g., at the beat drop or major location shift). If using a stylized `.yafx` transition (`burn_wipe`, `glow_burn_wipe`), ensure opening titles have already faded out so text and transition never collide.
- **One Focal Effect Rule**: Never stack color filters + heavy glow + shake + kinetic text simultaneously.

---

## 5. Audio & Mixing Discipline
- **Music Track Drives the Cut**: Start the BGM at a strong phrase or pre-drop build-up (trim dead 10-second musical intros).
- **Camera Audio Hygiene**: Mute noisy/windy B-roll camera audio (`has_audio: false`). Keep selective diegetic sound moments (e.g., engine rev, waves, applause, espresso pour) blended at `-14` to `-20 dB` with `100 ms` fades for tactile realism.
- **Outro Tail**: Fade BGM out cleanly over `800–1500 ms` on a natural bar ending.

---

## 6. Safe Zones & Typography (`9:16`)
- **Top Safe Margin**: Keep all titles **below `12%`** from top.
- **Bottom Safe Margin**: Keep captions **above `18%`** from bottom.
- **Right Safe Margin**: Keep right-aligned elements **left of the rightmost `14%`** (platform like/comment/share stack).
- **Palette**: 1 neutral white (`#FFFFFFFF`) + at most 1 accent pulled from the footage's dominant color. Entrance `ease_out` (`250–350 ms`), exit `ease_in` (`200–300 ms`).

---

## 7. Genre-Specific Anti-Patterns (Avoid)
- ❌ Putting a different flashy transition on every single 1-second cut (visual nausea).
- ❌ Cropping `2.35:1` cinematic footage `4.2x` into `9:16`, turning faces into blurry blobs.
- ❌ Letting titles overlap the beat-drop transition or get hidden behind the TikTok/Douyin caption overlay.
- ❌ Leaving raw windy mic audio underneath the music track.

---

## 8. Edit Script Skeleton & Checkpoints

| # | Timeline `[start, end)` ms | Asset | Source `in` ms | Speed | Framing | Beat / Purpose | Transition |
|---|---|---|---|---|---|---|---|
| 1 | `0 – 2000` | `hero_wide.mp4` | `3200` | `1.0x` | `1.0` (3-Zone) | Visual hook + top title (`0–1700 ms`) | Hard cut |
| 2 | `2000 – 3800` | `detail_a.mp4` | `1500` | `1.0x` | `1.0` (native 9:16) | Build-up beat 1 (close-up motion) | Hard cut |
| 3 | `3800 – 5500` | `action_b.mp4` | `6000` | `1.0x` | `1.0` (3-Zone) | Build-up beat 2 (pre-drop rise) | `cross_dissolve` 350ms (drop) |
| 4 | `5500 – 6500` | `peak_1.mp4` | `2100` | `0.5x` | `1.0` (native 9:16) | Drop hit 1 — slow-mo hero action | Hard cut (on beat) |
| 5 | `6500 – 7500` | `peak_2.mp4` | `4400` | `1.0x` | `1.0` (3-Zone) | Drop hit 2 — wide contrast shot | Hard cut (on beat) |
| 6 | `7500 – 11000` | `resolve.mp4` | `8000` | `1.0x` | `1.0` (3-Zone) | Breathing resolve + end card / fade | Fade out |

**Step 6 Checkpoints**:
1. `900 ms` — Hook title safe-zone clearance & 3-Zone layout balance.
2. `5500 ms` — Beat-drop transition cleanliness (no text collision, no muddy frames).
3. `6000 ms` — Fast-cut subject sharpness & readability (`scale <= 1.8x`).
4. `9500 ms` — Closing frame color consistency & bottom/right safe-zone clearance.
