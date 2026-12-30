---
name: yacut-craft
description: >-
  Editorial craft, visual taste, anti-AI-slop guardrails, fast-path vs.
  full-director routing, text/ASR-first footage triage, storyline construction,
  pacing choreography, speech-boundary integrity, and industry editing
  templates (talking-head, 9:16 vertical reel, narrative vlog, brand promo,
  tutorial/screencast, commentary/recap) for AI video-editing agents. Use before analyzing raw
  clips, shaping a storyline, planning an Edit Script, choosing
  cuts/transitions/typography, or performing visual composition self-review.
version: "1.2.0"
license: MIT
repository: https://github.com/chianghuan/YACut-craft
metadata:
  author: Jiang Huan
  version: "1.2.0"
  repository: https://github.com/chianghuan/YACut-craft
---

# YACut Editorial Craft Upstream Index

Apply real-world editorial judgment, visual restraint, and genre-appropriate pacing to every video edit. **Technical validity (passing validation, zero black frames) is necessary but never sufficient.**

> **IMPORTANT — Do Not Use Standalone**: `yacut-craft` is the upstream editorial library automatically bundled inside **[`yacut-editor`](https://github.com/chianghuan/YACut-plugin)** (`skills/yacut-editor/references/craft/`). Do **not** install `yacut-craft` without `yacut-editor`. If this file was accidentally loaded standalone, **load `yacut-editor` (`SKILL.md`) before touching any media files**—all media probing, `16 kHz` audio extraction, contact-sheet inspection, Draft v1 JSON authoring, validation, and YACut Review Deck preview delivery must run through `yacut` CLI / `yacut-editor` (never improvise with `ffmpeg`, `ffprobe`, or external `whisper`).

---

## Craft Routing Pipeline

### 0. Track Triage: Fast-Path vs. Full Director SOP
Choose workflow depth by **clip count, cumulative raw duration, and prompt specificity**:
- **Fast-Path (轻量快通道)** — **`<= 3` source clips AND `<= 3 min` (`180 s`) total raw footage AND explicit user instructions** (e.g., trim head/tail, remove dead air + add subtitles on one talking-head clip, speed up a short screencast wait, add a title card):
  - Still enforce **Stage 1 Aesthetic Guardrails** and **Stage 4 Veto Gates**, but skip long-form theme/act essays—write a **5–8 line Mini Edit Plan** (canvas/preset, cut & speech-margin table, caption/audio notes) and build the timeline directly.
- **Full Director SOP (导演全流程)** — **`> 3` source clips OR `> 3 min` cumulative raw footage OR open-ended creative editing** (montage, vlog, multi-clip talking-head, promo, interview, ceremony, or custom genre):
  - Execute the **Text/ASR-First Triage + Pre-Edit Director Funnel** (Stage 2) and route via **Stage 3** (load 1 matching **Industry Template**, or use **Template-Free / First-Principles / Hybrid** mode when no template fits or the user declines templates).

### 1. Aesthetic Guardrails (Always Apply)
Load **[references/aesthetic-guardrails.md](references/aesthetic-guardrails.md)** before choosing framing, transitions, or typography:
- **Bidirectional Aspect Integrity (`scale <= 1.8x`)**: Never force-fill `16:9` into `9:16` (default to **3-Zone Framed Vertical Layout**) or `9:16` into `16:9` (exclude stray vertical clips from fast landscape montages, or frame essential vertical story clips via diptych/triptych or dimmed backdrop). Protect `>= 1080p` sharpness on text-dense screen captures.
- **Editorial Restraint, Motion Physics & Visual Craft Layers**: Default to clean hard cuts; sync *small local accents* (never whole-frame zoom/flash spam) to beats; scale overlays from `0.90–0.96` (never `0.0`) with `60–120 ms` stagger; keep 1–2 cohesive `.yafx` transition styles (including on-demand bare-directory `.yafx` packages) and zero fake player progress bars. Cap procedural vector callouts/charts (`type: "graphic"`) at `1–2` clarifying elements (zero PPT clutter; load **[references/motion-and-chart-design.md](references/motion-and-chart-design.md)** when designing charts, counters, or info-card motion), reserve bold `1–3` word Track Matte cutouts (`tracks[].matte`) for `1–2` hero beats, and prefer **one unified adjustment layer** over duplicate per-clip color filters.
- **Typography, Reading Time & Safe Zones**: 1 neutral text color + at most 1 restrained accent; `>= 28 px` on `1080p` (`>= 4.5:1` contrast); hold post-entrance text for `words/3 + 1.0 s` (`chars/4.5 + 1.0 s`); use monospace fonts or fixed-edge anchors for live counters and real word timestamps for karaoke; protect faces, active UI targets, and `9:16` platform UI margins.
- **Honest Pushback & Zero Fabrication**: Flag real asset/prompt conflicts upfront, and never invent unrecorded emotions, plot events, or metrics in captions.

### 2. Text/ASR-First Triage & 6-Step Pre-Edit Director Funnel *(Full Director SOP)*
Load **[references/pacing-and-storyboard.md](references/pacing-and-storyboard.md)** and run the funnel in order before writing timeline milliseconds:
1. **Text/ASR-First Footage Audit (先文本/ASR 初筛，后按需看图)**: Invoke **`audio-inspect`** first for metadata + audio loudness/silence scans (plus BGM `--beats` for BPM, beat timestamps, and energy drops on music-driven edits) and word-level transcripts to prune misfires, recording cues, and duplicate NG takes *in text*. Then invoke **`video-inspect`** (`--detect-scenes` for scene cuts/`static_ranges`/`black_frames`, and `--contact-sheet auto --by-scene` on shortlisted multi-shot clips) to grade roles (`Hero / A-roll / B-roll / Bridge / Reject`) without flooding context.
2. **Theme Inference (主题推测)**: Distill user intent + strongest asset evidence into a **1-sentence Core Thesis (Logline)**.
3. **Tone & Aesthetic Direction (确定调性)**: Separate *Genre* from *Tone*—lock emotional voice, color feel, typography restraint, and sonic driver.
4. **Shot Curation & Casting (素材选择)**: *Usable != worthy of screen time.* Anchor on 3–5 Hero shots (`Hook`, `Peak/Turn`, `Payoff`), pair complementary shot scales, and actively discard redundant/off-theme clips.
5. **Storyline Construction (定故事线)**: Break `001 → 020` filename order into a **3–5 act un-shuffleable spine**; aggregate same-scene shots into `2–4` shot units without `A → B → A` ping-ponging.
6. **Pacing & Rhythm Choreography (定节奏编排)**: Shape the whole-film energy & breathing wave, speech margins (`40–80 ms` waveform edge / `80–120 ms` pre & `150–220 ms` post word-ASR), J/L-cuts, clip LUFS leveling + section-level 2-state BGM envelope, and compile the **Standard Edit Script**.

### 3. Industry Template Selection *(Optional Accelerators — Never Force-Fit)*
Enforce **Priority Hierarchy**: **`User Explicit Intent > Stage 2 Director Funnel > Stage 3 Industry Templates`**, while **Stage 1 Aesthetic Guardrails, speech-boundary integrity, and Stage 4 Veto Gates ALWAYS hold**. Load **only the matching template** when the project fits one cleanly:

| Content Type | 中文场景 | Template Reference | Primary Editorial Driver |
| :--- | :--- | :--- | :--- |
| **Talking-Head / Knowledge / Commentary** | 口播快剪 | [templates/talking-head.md](references/templates/talking-head.md) | Spoken clarity, dead-air/stumble pruning, B-roll/punch-in coverage, clean subtitles |
| **9:16 Vertical Montage / Short-Form Reel** | 9:16 竖屏混剪 | [templates/vertical-reel.md](references/templates/vertical-reel.md) | 2-second hook, musical energy cuts, 3-Zone Framing for wide clips, `9:16` safe zones |
| **Narrative / Travel / Lifestyle Vlog** | Vlog 叙事 | [templates/vlog.md](references/templates/vlog.md) | Proactive story proposal, chapter curation, live room tone, J/L cuts, Turn Quiet Drop |
| **Brand Film / Product Launch / Promo** | 品牌/产品宣传片 | [templates/brand-promo.md](references/templates/brand-promo.md) | Problem-to-solution arc, hero product framing, disciplined brand palette, steady CTA |
| **Tutorial / Screencast / Walkthrough** | 教程与录屏讲解 | [templates/tutorial-screencast.md](references/templates/tutorial-screencast.md) | Outcome-first hook, `>= 1080p` UI legibility, wait/typing speed compression, clear cursor/terminal |
| **Commentary / Recap & Highlight Mix** | 解说混剪 | [templates/commentary-recap.md](references/templates/commentary-recap.md) | Tight punctuated narration interleaved with un-narrated original-audio emotional peaks & 3-layer ducking |

- **When NO Template Matches or the User Rejects Templates** *(see [pacing-and-storyboard.md](references/pacing-and-storyboard.md) §1.5)* — **do NOT load any `templates/*.md` and never shoehorn**:
  - **User Rejects Templates / Chronological Clean Assembly / User Script**: Preserve capture order (or user script), prune only dead air/misfires/retakes, skip forced 3-act shuffling, hyper-hooks, unrequested titles, and unrequested BGM, while keeping Stage 1/4 physical & audio guardrails.
  - **Unmatched Genre (e.g., 2-person interview/podcast, wedding/event ceremony, dance/music performance, sports/gaming highlights, documentary)**: Derive pacing from first principles across 4 axes—*(1) Primary driver* (dialogue & reaction vs. intact physical/musical performance vs. real-time chronology), *(2) Pause semantics* (preserve `0.5–1.5 s` conversational/emotional pauses & applause), *(3) Angle/reaction coverage over restless zoom-ins*, and *(4) Clean diegetic sound (`no BGM` when live music/speech carries the scene)*.
  - **Hybrid / Reference-Driven**: For multi-mode films (e.g., *Vlog + mid-video software demo*), load **1 primary spine template** and apply secondary rules only to the bounded chapter; when given a **reference video**, extract its measured ASL, act proportions, and audio mix (`pacing-and-storyboard.md` Step 0) to override default template timings.

### 4. Composition & Editorial Veto Gates (Hard Fail Before Delivery)
Invoke **`video-inspect`** on representative rendered frames (overview sheet + `1–3` key frames, using `--safe-area` for margin overlays, `--show-bounds` for overlap audits, `--crop` for small text/UI legibility, and `--onion` for motion/easing checks) and **`audio-inspect`** for draft-level audio mix verification (`--waveform` + `audio at` for moment-level track balance, LRA, and silent-gap scans). **FAIL and revise** if **any** of the following is true:
- [ ] Main subject or UI/code text is cropped off-frame, cut in half, or softened/blurry from `scale > 1.8`.
- [ ] Title, subtitle, or PiP overlaps a face, active UI target, or outgoing text, clips at canvas edges, collides with `9:16` platform UI chrome, lacks `>= 4.5:1` contrast, flashes faster than reading time, or jitters from per-frame `font_size` animation / unanchored live counters.
- [ ] Frame composition looks accidental (raw unframed black pillarboxes/letterboxes, dead opaque black title slates, or frozen last-frame padding).
- [ ] Captions or callouts fabricate unrecorded feelings, events, or metrics not grounded in the footage or user input.
- [ ] Effects look muddy or compete with active text, or color/exposure looks washed out (unconverted Log/HDR) or harshly mismatched across adjacent shots.
- [ ] Spoken dialogue is truncated mid-word/mid-sentence, BGM drowns out speech, or second 0–1 opens in dead silence.
