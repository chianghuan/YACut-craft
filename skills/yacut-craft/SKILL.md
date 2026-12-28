---
name: yacut-craft
description: >-
  Editorial craft, visual taste, anti-AI-slop guardrails, shot pacing,
  storyboarding SOP, and industry editing templates (talking-head, 9:16
  vertical reel, narrative vlog, brand promo) for AI video-editing agents.
  Use before planning an Edit Script, choosing cuts/transitions/typography,
  handling aspect-ratio mismatches, or performing visual quality self-review.
version: "1.0.0"
license: MIT
repository: https://github.com/chianghuan/YACut-craft
metadata:
  author: Jiang Huan
  version: "1.0.0"
  repository: https://github.com/chianghuan/YACut-craft
---

# YACut Editorial Craft Skill

Apply real-world editorial judgment, visual restraint, and genre-appropriate pacing to every video edit. **Technical validity (no black frames, passing validation) is necessary but never sufficient.**

> **Execution Pairing**: This skill defines *what makes an edit look and feel good* (pure editorial craft). When executing edits with the local `yacut` CLI, pair it with `yacut-editor`. It also applies cleanly to any other timeline/NLE workflow.

---

## Craft Routing Pipeline

Follow these four stages in order whenever planning, authoring, or reviewing a video edit:

### 1. Aesthetic Guardrails (Always Read First)
Before choosing framing, transitions, typography, or effects, load:
- **[references/aesthetic-guardrails.md](references/aesthetic-guardrails.md)**

Key non-negotiables:
- **Hard Scale Ceiling (`<= 1.8x`)**: Never force-fill `16:9` or `2.35:1` footage into `9:16` with blurry `3x–4x` crops. Default to the **3-Zone Framed Vertical Layout** (or recommend native `16:9`).
- **Editorial Restraint**: Default to clean hard cuts; one focal effect at a time; never stack loud filters + heavy outlines + busy transitions.
- **Typography & Safe Zones**: 1 neutral text color + at most 1 restrained accent; protect faces and `9:16` platform UI margins (top `>12%`, bottom `>16%`, right `>12%`).
- **Honest Pushback**: Call out real asset/prompt conflicts *before* authoring the timeline.

### 2. Shot Pacing & Edit Script SOP
To structure the narrative arc, cut rhythm, audio bridges, and timeline plan, load:
- **[references/pacing-and-storyboard.md](references/pacing-and-storyboard.md)**

Covers:
- **Hook → Body → Payoff / CTA** pacing architecture
- **J-cuts & L-cuts**, action cuts, shot-scale progression, and audio-visual beat alignment
- **Standard Edit Script Format** (Deliverable Spec, Shot List & Handle Check, Audio Plan, Overlay Plan, Verification Checkpoints)

### 3. Industry Template Selection
Classify the footage and user intent, then load **only the matching template** from `references/templates/`:

| Content Type | 中文场景 | Template Reference | Primary Editorial Driver |
| :--- | :--- | :--- | :--- |
| **Talking-Head / Knowledge / Commentary** | 口播快剪 | [templates/talking-head.md](references/templates/talking-head.md) | Spoken clarity, tight dead-air removal, B-roll/punch-in coverage, readable subtitles |
| **9:16 Vertical Montage / Short-Form Reel** | 9:16 竖屏混剪 | [templates/vertical-reel.md](references/templates/vertical-reel.md) | 2-second hook, beat-synced cuts, 3-Zone Framing for wide clips, platform safe zones |
| **Narrative / Travel / Lifestyle Vlog** | Vlog 叙事 | [templates/vlog.md](references/templates/vlog.md) | Story arc, natural room tone, J/L cuts, breathing room, visual variety |
| **Brand Film / Product Launch / Promo** | 品牌/产品宣传片 | [templates/brand-promo.md](references/templates/brand-promo.md) | Problem-to-solution arc, hero product framing, disciplined brand palette, crisp CTA |

> Never force one genre's habits onto another (e.g., do **not** aggressively strip natural pauses in a cinematic vlog, and do **not** leave 1.5 s dead air in a fast-paced talking-head reel).

### 4. Self-Review Veto Gates (Hard Fail Before Export)
When inspecting rendered checkpoints / contact sheets (e.g., Step 6 in `yacut-editor`), **FAIL and revise** if **any** of the following is true:
- [ ] Main subject is cropped off-frame, cut in half, or softened/blurry from `scale > 1.8`.
- [ ] Title or subtitle overlaps a face, clips at canvas edges, collides with `9:16` platform UI chrome, or lacks contrast against the background.
- [ ] A transition or stylized effect looks jarring, muddy, or competes with active text on screen.
- [ ] Color or exposure looks washed out (unconverted Log/HDR) or harshly mismatched across adjacent cuts.
- [ ] Audio cuts clip abruptly (missing micro-fades), BGM drowns out dialogue, or pacing stalls in the first 3 seconds.

Never sign off an edit merely because "it rendered without errors."
