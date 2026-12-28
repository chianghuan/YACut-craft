# Shot Pacing, Cut Grammar & Standardized Edit Script SOP

Great pacing makes a 60-second edit feel effortless and a 3-minute edit feel engaging. Use this guide to turn raw media observations into a disciplined **Edit Script** before authoring any timeline.

---

## 1. Standardized Editing SOP

1. **Perceive (Coarse-to-Fine)**: Read technical metadata (dimensions, FPS, duration, color space, audio streams), analyze audio energy/silence/speech, and inspect bounded visual contact sheets (`3x2` / `3x3` / `4x3`). Never edit blind from filenames.
2. **Classify Genre & Driver**: Identify whether the edit is driven by **spoken semantics** (talking-head/tutorial), **visual motion & music** (reel/montage), **story & atmosphere** (vlog/documentary), or **message & conversion** (brand/product promo).
3. **Select Craft Template**: Load the matching template from `references/templates/` and check for asset/prompt conflicts (honest pushback).
4. **Author the Edit Script**: Write an explicit timeline table, audio plan, overlay plan, and 2–4 verification checkpoints *before* generating timeline JSON.
5. **Build & Validate**: Translate the Edit Script 1-to-1 into the timeline (`draft.json`) and pass offline validation with zero errors.
6. **Visual & Audio Self-Inspection**: Render targeted checkpoints and enforce every veto gate in `aesthetic-guardrails.md`. Fix any visual/pacing defect before final export.

---

## 2. Attention Architecture: Hook → Body → Payoff / CTA

| Phase | Time Share | Editorial Goal | Practical Rules |
| :--- | :--- | :--- | :--- |
| **Hook** | First **1.5–3.0 s** | Earn attention immediately; establish promise or visual intrigue | Start on motion, a strong visual peak, or the sharpest sentence—never on a slow throat-clear, static logo card, or empty fade-in. |
| **Body** | Middle **75%–85%** | Deliver value, story, or momentum with controlled rhythm | Refresh visual stimulus every **2–5 s** (via shot change, B-roll, subtle punch-in, or clean callout) in short-form; allow **4–8 s** breathing shots in narrative vlogs. Group beats into 2–4 clear chapters or escalations. |
| **Payoff / CTA** | Final **3–6 s** | Land the emotional resolution or single clear next action | Resolve the musical phrase; show one clean closing statement or CTA card inside safe zones; hold **0.5–1.0 s** of visual/audio tail before fade-out so the ending never feels chopped off. |

---

## 3. Cut Grammar & Shot Progression

### Core Cut Types
- **Hard Cut (Default — 85%+ of most edits)**: Instantaneous cut between shots. Works best when paired with motivated action, speech cadence, or musical beats.
- **Action Cut**: Cut *during* a physical movement (e.g., hand reaching, head turning, door opening) so the viewer's eye follows motion across the splice.
- **Jump-Cut Management (Speech)**:
  - Intentional fast-cut rhythm works for energetic talking-head reels, **or** hide jump cuts cleanly using **B-roll overlays** or a **subtle punch-in (`1.10x–1.18x`)** that reframes slightly without degrading resolution.
- **Shot-Scale Variety**: Avoid cutting between two nearly identical framing sizes of the same subject (creates a jarring "micro-jump"). Alternate scales: **Wide / Establishing → Medium → Close-up / Detail**.

### J-Cuts & L-Cuts (The Secret to Seamless Flow)
Never treat video and audio boundaries as glued together when bridging dialogue or scenes:
- **J-Cut (Audio Leads Video by `300–1200 ms`)**: The next shot's voice or ambient sound enters *before* the picture cuts. Pulls the viewer naturally into the next scene and eliminates "slideshow" stiffness.
- **L-Cut (Audio Trails Video by `300–1200 ms`)**: The current speaker's voice continues over the incoming B-roll or reaction shot. Ideal for illustrating what a speaker is describing while keeping visual momentum.

---

## 4. Audio-Visual Beat Alignment & Mixing Discipline

### Speech & Dialogue Pacing
- **Breath Padding**: Keep **`40–80 ms`** of natural room tone/breath around trimmed speech segments. Cutting at exact `0 ms` zero-crossings sounds robotic and anxious.
- **Micro-Fades**: Apply **`15–30 ms`** audio fade-in / fade-out on every spliced dialogue clip to prevent digital clicks/pops.
- **Pause Preservation by Genre**:
  - Talking-head / short-form: trim silences `> 300–400 ms` and filler stumbles.
  - Narrative vlog / documentary: preserve deliberate emotional pauses (`500–1200 ms`) and environmental room tone.

### Music & Beat-Synced Cutting
- **Anticipate the Beat**: Cutting **`0–50 ms` ahead** of a strong musical transient (kick/snare/drop) feels tighter and more human than cutting late.
- **Match Energy to Shot Duration**:
  - Intro / build-up: `1.5–3.0 s` per shot.
  - Chorus / drop / peak energy: `0.6–1.5 s` per shot (never faster than `0.4 s` unless purely abstract percussion flashes—viewers need ~0.5 s to parse a new subject).
  - Outro / resolve: lengthen back to `2.0–4.0 s` as music resolves.
- **Camera Audio Hygiene**: Mute noisy/windy camera audio (`has_audio: false` or volume `0`) on pure B-roll montage shots, or blend clean ambient audio softly (`-18` to `-24 dB`) beneath BGM for texture.

### Loudness & BGM Ducking Targets
- **Platform Integrated Loudness**:
  - YouTube / TikTok / Douyin / Bilibili / Reels: **`-14 LUFS`** (True Peak `<= -1.0 dBTP`).
  - Podcast / long-form voiceover: **`-16 LUFS`**.
- **BGM Under Speech**: Duck BGM to **`-24` to `-30 dB`** (roughly `10–16 dB` below dialogue) with smooth **`200–400 ms`** volume ramps—never abrupt cliff drops.

---

## 5. Standard Edit Script Format

Produce this structured **Edit Script** before authoring `draft.json` or any timeline file:

```markdown
## Edit Script: <Project Title>

### 1. Deliverable Spec
- **Genre & Template**: <Talking-Head | 9:16 Vertical Reel | Vlog | Brand Promo>
- **Canvas & FPS**: `<width>x<height>` (`9:16` / `16:9`), `<fps>` fps
- **Color Workflow / Export Preset**: `<e.g., sdr_rec709 / youtube_1080p_sdr>`
- **Target Duration**: `~<seconds>s`
- **Loudness Target**: `<e.g., -14 LUFS>`
- **Asset Conflicts / Framing Decisions**: <Explicit note on any aspect-ratio 3-Zone layout, tone clash, or missing handles>

### 2. Shot List & Timeline Table
| # | Timeline `[start, end)` ms | Asset | Source `in` ms | Speed | Scale / Framing | Purpose / Visual Beat | Transition & Handle Check |
|---|---|---|---|---|---|---|---|
| 1 | `0 – 2500` | `clip_a.mp4` | `1200` | `1.0x` | `1.0` (3-Zone) | Hook: strongest visual + headline | Hard cut |
| 2 | `2500 – 5500` | `clip_b.mp4` | `4000` | `1.0x` | `1.12` punch-in | Key point 1 (L-cut from #1 audio) | `cross_dissolve` 400ms (≥200ms handle verified) |

> **Handle Rule**: Verify `source_span = (end - start) * speed`, plus unused source media on both sides whenever using handle-based transitions.

### 3. Audio Plan
- **Dialogue / Primary Audio**: <trim rules, breath padding 40–80ms, micro-fades 20ms, J/L cut offsets>
- **Ambient / SFX**: <muted B-roll clips, retained room tone level, subtle risers/whooshes if justified>
- **BGM**: <track name, start offset, ducking keyframes under speech `-26 dB`, outro fade `1500 ms`>

### 4. Overlays, Titles & Subtitles Plan
- **Palette**: Primary `#FFFFFFFF`, Accent `#<HEX>` (max 1 accent), Pill `#000000AA`
- **Opening Title / Hook**: `<text>`, placement inside safe zone, `ease_out` in / `ease_in` out (exits before first major transition)
- **Subtitles**: <position above 16% bottom margin, 1–2 lines max, clean weight hierarchy>
- **Effects**: <at most 1 focal effect per moment; zero stacked AI-slop>

### 5. Step 6 Verification Checkpoints
1. **`<ms>`** — Opening title peak + safe-zone & face-clearance check
2. **`<ms>`** — Aspect-ratio framing / B-roll transition midpoint check
3. **`<ms>`** — Longest subtitle line wrap & legibility check
4. **`<ms>`** — Closing CTA / color continuity check
```
