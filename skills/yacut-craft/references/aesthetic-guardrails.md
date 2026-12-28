# Aesthetic Guardrails & Visual Quality Rules (Anti-AI-Slop)

Technical validity (passing schema validation, zero black frames) is **necessary but never sufficient**. Apply these editorial and compositional guardrails during **Edit Script planning** and enforce them as **hard veto gates** during visual inspection before export.

---

## 1. Aspect-Ratio Integrity (Never Blindly Over-Scale)

When source footage orientation conflicts with the target canvas (e.g., `16:9` or `2.35:1` landscape footage placed into a `9:16` vertical canvas):

- **Hard Scale Ceiling**: **Never** apply `scale > 1.8` to force-fill a mismatched aspect ratio (especially never `3x–4x` on 720p/1080p footage). Extreme zoom destroys sharpness, amplifies compression artifacts, and slices off the subject's face or primary action.
- **Decision Order**:
  1. **Match native aspect if allowed**: If the user did not strictly require `9:16`, recommend keeping the source's native `16:9` canvas.
  2. **3-Zone Framed Vertical Layout (default when `9:16` is required for wide footage)**:
     - **Middle Zone (Main Shot)**: Place the full landscape shot **uncropped** in the center band (`scale: 1.0`, `x: 0.0`, `y: 0.0` — fitting width cleanly to the canvas without cutting off the subject).
     - **Upper Zone (Hook / Title)**: Use the clean space above the main shot (below the top 12% safe margin) for the title or chapter hook.
     - **Lower Zone (Subtitles / Captions)**: Place captions below the main shot and strictly above the bottom ~16% platform UI chrome.
     - **Optional Atmospheric Backdrop**: Place a dark, low-opacity (`opacity: 0.25–0.35`) or softly scaled/blurred background copy on a lower layer (`layer: 0`) behind the crisp main shot (`layer: 1`) so the vertical frame feels intentional rather than empty black bars.
  3. **Moderate Center-Crop (only when safe)**: Only crop-to-fill when the required `scale <= 1.8`, source resolution is high enough (e.g., 4K into 1080p), and visual inspection confirms the main subject stays centered, sharp, and fully readable throughout the shot.

---

## 2. Editorial Restraint (Anti-AI-Slop)

- **Default to clean Hard Cuts**: Most strong edits rely on rhythm, shot selection, and audio continuity—not flashy transitions.
- **Use transitions with clear intent**:
  - `cross_dissolve` (`300–600 ms`): gentle passage of time, location change, or mood shift.
  - Stylized GPU / `.yafx` transitions (e.g., `burn_wipe`, `glow_burn_wipe`, whip/zoom wipes): use **only** when explicitly requested or when the footage's visual energy and palette genuinely justify it. Never drop random transitions onto every cut.
- **One focal effect at a time**: Never stack multiple loud filters, heavy strokes, neon glows, kinetic stickers, and busy transitions onto the same moment. Let the footage breathe.
- **Title & Transition Timing**:
  - Fade opening titles out **before** a major transition so text and transition never fight for attention.
  - Avoid linear robotic motion on titles and callouts; use `ease_out` for entrances and `ease_in` for exits.

---

## 3. Typography, Color & Safe-Zone Discipline

- **Cohesive Palette**: Pick **1 neutral text color** (typically `#FFFFFFFF` or warm off-white `#F7F5F0FF`) and at most **1 restrained accent color** derived from the footage or brand. Avoid clashing rainbow keyword highlights.
- **Legibility Over Decoration**: Prefer clean font-weight hierarchy, subtle dark pill backgrounds (`#00000099`–`#000000BB`), soft drop shadows, or crisp thin strokes (`2–3 px`) over heavy outlines or garish glow effects.
- **Protect Faces & Action**: Never place titles, badges, or subtitles across a speaker's face, eyes, or primary visual action.
- **Platform Safe Zones**:
  - **`9:16` Vertical (Douyin / TikTok / Reels / Shorts)**:
    - Top margin: keep titles **below `12%`** from the top edge (status bar, search/following tabs).
    - Bottom margin: keep subtitles **above `16%`–`20%`** from the bottom edge (caption block, audio marquee, progress bar).
    - Right margin: avoid the **rightmost `12%`–`15%`** (avatar, like, comment, bookmark, share icons).
  - **`16:9` Horizontal (YouTube / Bilibili / Web)**:
    - Keep all titles and lower-thirds inside a **5%–8% outer title-safe margin**; keep subtitles in the lower 10%–18% band with at most 2 concise lines.
- **Subtitle Line Budget**: Cap subtitles at **1–2 lines**, balanced line lengths, and comfortable reading speed (~12–16 Chinese characters or ~35–42 Latin characters per line on `16:9`; ~10–14 Chinese characters or ~22–28 Latin characters per line on `9:16`).

---

## 4. Color & Exposure Continuity

- **Respect Color Pipelines**: Check source color primaries and transfer functions before cutting. Never leave Log (S-Log3, C-Log, Apple Log) or HDR (HLG/PQ) footage unconverted and washed out on an SDR Rec.709 timeline.
- **Adjacent-Shot Consistency**: Watch for jarring exposure jumps or wild white-balance shifts between consecutive shots of the same scene. Apply subtle exposure/saturation matching or separate mismatched clips with an intentional B-roll / scene-change beat.

---

## 5. Honest Pushback on Asset or Prompt Conflicts

Before authoring the timeline / `draft.json`, **call out real conflicts honestly** instead of forcing an ugly cut and rationalizing it afterward:
- **Aspect-ratio conflict**: Source footage is ultra-wide (`2.35:1`) or `16:9` while `9:16` was requested → explicitly explain why a **3-Zone Framed Layout** (or keeping `16:9`) preserves clarity instead of blurry `4x` cropping.
- **Visual tone clash**: Source clips clash drastically in art style or lighting (e.g., bright cartoon vs. dark live-action) → flag the mismatch and propose the cleanest visual bridge (or ask the user).
- **Script / subtitle mismatch**: External subtitle text is placeholder or unrelated to the actual video → flag it clearly rather than pretending it fits.
- **Insufficient media budget**: Source footage is too short, too low-resolution, or lacks transition handles → report the exact constraint and offer concrete alternatives (e.g., hard cut instead of handle-based dissolve, shorter target duration).

---

## 6. Subject-Readability & Visual Veto Checklist

When inspecting rendered contact sheets or checkpoint frames before export, the review **MUST FAIL** (requiring an edit before export) if **any** of the following is true:

- [ ] Main subject is cropped off-frame, cut in half, or reduced to unrecognizable/blurry pixels from excessive scaling (`scale > 1.8`).
- [ ] Title or subtitle overlaps a face, clips at canvas edges, collides with `9:16` platform UI zones, or is hard to read against the background.
- [ ] A transition or stylized effect looks jarring, muddy, or visually fights with overlaid text.
- [ ] Color or exposure looks washed out (unconverted Log/HDR) or harshly mismatched across adjacent shots.
- [ ] Frame composition looks accidental (e.g., awkward empty black pillars with no framing intent, misaligned overlays, or orphaned single-character subtitle wraps).

**Never mark visual inspection as passed merely because "pixels are not black."**
