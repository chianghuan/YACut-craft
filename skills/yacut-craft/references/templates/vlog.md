# Industry Template: Narrative Vlog (Vlog 叙事)

Best for travel stories, daily life, studio/behind-the-scenes diaries, and documentary-style creator videos where **story, atmosphere, emotional pacing, and natural audio** matter more than rapid-fire cuts.

---

## 1. Deliverable Spec
- **Aspect Ratio**: `16:9` (`1920x1080` or `3840x2160`) default for YouTube / Bilibili; `9:16` (`1080x1920`) for vertical mini-vlogs (use 3-Zone Framing if source clips are landscape).
- **FPS**: `24 fps` or `30 fps` (preserve native cinematic cadence).
- **Typical Duration**: `1–3 min` (mini-vlog) or `5–15 min` (full story vlog).
- **Loudness Target**: `-14 LUFS` (YouTube / Bilibili).

---

## 2. Structure & Pacing Breakdown

| Section | Time Share | Editorial Goal & Execution |
| :--- | :--- | :--- |
| **Cold Open / Teaser (情绪引子)** | `0 – 8 s` | Open with an atmospheric sensory moment (ambient sound + movement) or an intriguing mid-story highlight, followed by a clean title card over a wide establishing shot. |
| **Act 1 — Arrival & Context (起)** | `10% – 25%` | Establish where we are, who is here, and what the day/trip is about. Combine wide establishing shots (`3–5 s`) with casual voiceover or on-camera intro. |
| **Act 2 — Journey & Micro-Stories (承 / 转)** | `25% – 80%` | Alternate between **active moments** (dialogue, hands working, walking, tasting) and **breathing montages** (`1.5–3.5 s` shots set to music). Let real environmental audio (coffee machine, footsteps, rain, street chatter) shine through. |
| **Act 3 — Reflection & Warm Close (合)** | Final `10% – 15%` | Slow the shot length back down (`4–7 s`), resolve the narrative thread with a brief closing reflection, and let the final wide shot + ambient sound/music linger before fading out. |

---

## 3. Cut Grammar & Breathing Room
- **Do NOT Over-Cut**: Unlike talking-head fast cuts, **preserve natural pauses (`500–1200 ms`)**, eye contact, smiles, and room tone. Over-trimming destroys the human warmth of a vlog.
- **J-Cuts & L-Cuts Are Essential**:
  - Use **J-cuts (`400–1000 ms`)** to bring in the sound of the next location (train doors, café chatter, ocean waves) *before* cutting visually to that location.
  - Use **L-cuts (`400–1200 ms`)** to let the creator's sentence finish over B-roll of what they're looking at or experiencing.
- **Shot-Scale Sequence**: Tell mini-scenes in 3–5 shots: **Establishing Wide → Medium Subject → Close-Up Detail (hands/food/object) → Reaction / Environment**.
- **Transitions**: Default to hard cuts within a scene; use a gentle **`cross_dissolve` (`400–600 ms`)** or clean **fade-through-black (`500–800 ms`)** strictly to signal time-of-day or major location changes.

---

## 4. Audio & Atmosphere Mixing
- **Layered Soundscape**:
  1. **Dialogue / Voiceover**: Natural, unhurried, `20–30 ms` micro-fades on splices.
  2. **Natural Room Tone / Ambient Audio**: Keep clean environmental clips at **`-16` to `-22 dB`** (never mute everything into a sterile music-only vacuum unless camera wind noise is unusable).
  3. **BGM (Warm & Unobtrusive)**: Duck to **`-24` to `-30 dB`** under speech, rise to **`-14` to `-18 dB`** during pure visual breathing montages, with smooth `400–600 ms` volume ramps. **Allow quiet stretches with zero BGM** so music regains emotional weight when it returns.

---

## 5. Color, Typography & Visual Restraint
- **Color Continuity**: Match exposure and white balance across shots from the same location/time-of-day. Convert any Log/HDR camera footage properly before grading—never ship flat, grey unconverted Log clips.
- **Minimalist Typography**:
  - Location/time stamps (e.g., `07:40 AM · KYOTO` or `DAY 02 · 晨光`): small, clean sans-serif or understated serif, placed cleanly inside the `8%` title-safe corner, held for `2.5–3.5 s` with gentle `ease_out` / `ease_in`.
  - Subtitles (when included): clean neutral white (`#FFFFFFFF`) with soft shadow or subtle translucent pill (`#00000088`), never loud gaming/karaoke styles.
- **No Stacked Effects**: Let composition, light, and natural motion carry the frame.

---

## 6. Genre-Specific Anti-Patterns (Avoid)
- ❌ Stripping every breath and pause like a high-pressure sales pitch.
- ❌ Wall-to-wall loud EDM/pop music that erases all natural location sound.
- ❌ Random glitch/burn/zoom transitions between peaceful everyday scenes.
- ❌ Mismatched color temperatures (e.g., freezing blue indoor clip next to orange outdoor clip) with no bridge or correction.

---

## 7. Edit Script Skeleton & Checkpoints

| # | Timeline `[start, end)` ms | Asset | Source `in` ms | Framing | Beat / Purpose | Audio / Transition |
|---|---|---|---|---|---|---|
| 1 | `0 – 4000` | `morning_window.mp4` | `2000` | `1.0x` | Atmospheric cold open + minimal title (`800–3400 ms`) | Natural room tone `-16 dB`; hard cut |
| 2 | `4000 – 9500` | `walk_street.mp4` | `12000` | `1.0x` | Act 1 establishing walk + location stamp | J-cut VO enters at `3500 ms`; BGM fades in `-26 dB` |
| 3 | `9500 – 13000` | `coffee_pour.mp4` | `4500` | `1.0x` | Close-up detail cutaway | L-cut VO finishes at `10500 ms`; pour SFX `-16 dB` |
| 4 | `13000 – 21000` | `cafe_talk.mp4` | `1000` | `1.0x` | Natural on-camera reflection (pauses preserved) | BGM ducked `-28 dB`; `cross_dissolve` 500ms (time shift) |
| 5 | `21000 – 28000` | `sunset_wide.mp4` | `7000` | `1.0x` | Act 3 warm resolve + closing line + quiet tail | BGM rises to `-16 dB`, fades out `1500 ms` |

**Step 6 Checkpoints**:
1. `2000 ms` — Opening title placement, typography restraint, and Log/color fidelity.
2. `11000 ms` — Close-up B-roll exposure/color match against adjacent street/café shots.
3. `17000 ms` — Subtitle readability & face clearance during on-camera speech.
4. `25500 ms` — Sunset wide-shot grading and clean transition/fade behavior.
