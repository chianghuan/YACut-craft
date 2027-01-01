<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.png">
    <img alt="YACut Craft" src="./assets/wordmark-light.png" height="54">
  </picture>
</p>

> Open-source upstream editorial craft, visual taste, pacing grammar, and industry editing template library for AI video-editing agents (bundled directly into [`YACut-plugin`](https://github.com/chianghuan/YACut-plugin))

[简体中文](./README.md) · **English**

![Status](https://img.shields.io/badge/status-pre--1.0%20WIP-orange)
![Format](https://img.shields.io/badge/format-Pure%20Markdown-blue)
[![License](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

> [!NOTE]
> **Active Pre-1.0 Development**: This repository maintains the pure-Markdown editorial craft rules and industry templates bundled directly into **[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin)** (`skills/yacut-editor/references/craft/`) for unified distribution across mainstream AI agents. Prebuilt `yacut` binaries are still being prepared — you currently need to build [`YACut-cli`](https://github.com/chianghuan/YACut-cli) from source and place `yacut` on `PATH`.

---

## Why YACut Craft?

In AI-assisted video editing, **technical validity (passing schema validation, zero black frames) is necessary but never sufficient**. `YACut Craft` distills real-world editorial judgment, pacing grammar, and visual restraint into structured pure-Markdown skills — preventing blurry 4x vertical crops, cluttered AI-slop effects, unreadable subtitles covering faces or platform UI, and aimless mechanical cuts.

### Three-Repository Architecture

The YACut ecosystem separates **rendering mechanics**, **agent execution**, and **editorial craft** into three independent repositories:

| Repository | Role | License |
| :--- | :--- | :--- |
| **[YACut-cli](https://github.com/chianghuan/YACut-cli)** | Cross-platform C++20 deterministic video/audio/color/GPU rendering engine (`yacut` CLI / SDK) | AGPLv3 / Commercial |
| **[YACut-plugin](https://github.com/chianghuan/YACut-plugin)** | Unified agent entry skill (`yacut-editor`, bundling `references/craft/`), Draft v1 schema references, & Review Deck MCP | MIT |
| **[YACut-craft](https://github.com/chianghuan/YACut-craft)** *(this repo)* | Upstream pure-Markdown editorial craft & template source repo: aesthetic guardrails, fast/full director SOP, & 6 industry templates (bundled via `YACut-plugin`) | **MIT** |

---

## What's Inside

### 1. Aesthetic Guardrails ([`aesthetic-guardrails.md`](skills/yacut-craft/references/aesthetic-guardrails.md))
- **Bidirectional Aspect-Ratio Integrity & UI Clarity**: Enforces a hard `scale <= 1.8x` crop ceiling; defaults `16:9` / `2.35:1` footage in `9:16` canvases to the **3-Zone Framed Vertical Layout**; handles stray `9:16` phone clips inside `16:9` projects (excludes from fast landscape montages, or frames essential dialogue clips via diptych/triptych or dimmed backdrop rather than raw pillarboxes); protects `>= 1080p` sharpness on text-dense screen captures.
- **Editorial Restraint & Dynamic `.yafx` Transitions (Anti-AI-Slop)**: Defaults to clean hard cuts; treats transitions as an open, programmable `.yafx` vocabulary (including `cross_dissolve.yafx`) rather than a fixed enum—agents either select a fitting `.yafx` package or **dynamically author custom `.yafx` transitions on demand** matched to shot motion, lighting, and genre while keeping 1–2 cohesive styles per film; overlays chapter titles onto live establishing shots (no dead full-black intertitle slates); enforces one focal effect at a time; fades opening titles out before major transitions with `ease_out` / `ease_in` curves.
- **Typography, Color & Safe-Zone Discipline**: 1 neutral primary color (`#FFFFFFFF`) + at most 1 restrained accent; high-contrast legibility pills or thin strokes; strict `9:16` platform UI safe zones (top `>12%`, bottom `>16%`, right `>12%`) and zero overlap with faces or active UI targets.
- **Honest Conflict Pushback & Anti-Fabrication**: Flags real asset/prompt conflicts *before* authoring the timeline; prohibits inventing unrecorded emotions, plot events, or metrics in captions (marking illustrative placeholders explicitly).
- **Composition & Subject-Readability Veto Gates**: Reviews 1 overview contact sheet + `1–3` representative content frames for subject sharpness, face/UI clearance, caption contrast, and color continuity.

### 2. Fast/Full Routing & 6-Step Pre-Edit Director Funnel ([`pacing-and-storyboard.md`](skills/yacut-craft/references/pacing-and-storyboard.md))
- **Fast-Path vs. Full Director Routing**: Uses a lightweight 5–8 line Mini Edit Plan when clips `<= 3`, cumulative raw duration `<= 3 min`, and user intent is explicit; runs the full 6-step Director Funnel for multi-clip, longer, or open-ended creative projects.
- **Text/ASR-First Footage Triage**: Batch-scans metadata & audio first, reuses external subtitles or extracts `16 kHz` audio for **multimodal LLM word-level transcription**, prunes misfires/cues/retakes in text, then samples visual contact sheets only for shortlisted shots (`Hero / A-roll / B-roll / Reject`) → **Theme Inference → Tone Lock → Shot Curation → Un-Shuffleable Storyline (with scene aggregation) → Pacing Wave**.
- **Unified Speech Padding & Clean Section Mixing**: Distinguishes waveform-edge padding (`40–80 ms`) from word-ASR padding (`80–120 ms` pre / `150–220 ms` post) with `15–30 ms` micro-fades; levels spoken clips via measured LUFS gain formula, applies a clean 2-state section BGM envelope, and stops at interactive preview by default rather than auto-exporting.
- **Standard Edit Script Format**: Copy-pasteable Markdown storyboard and timeline table with compression ratios, source handle verification, and Step 6 inspection checkpoints.

### 3. Industry Templates Catalog (`skills/yacut-craft/references/templates/`)

| Template | Chinese Scenario | File | Best For |
| :--- | :--- | :--- | :--- |
| **Talking-Head Fast Cut** | 口播快剪 | [`talking-head.md`](skills/yacut-craft/references/templates/talking-head.md) | On-camera knowledge sharing, commentary, reviews, founder updates |
| **9:16 Vertical Reel** | 9:16 竖屏混剪 | [`vertical-reel.md`](skills/yacut-craft/references/templates/vertical-reel.md) | Douyin / TikTok / Reels / Shorts beat-synced highlights & mixed-aspect montages |
| **Narrative Vlog** | Vlog 叙事 | [`vlog.md`](skills/yacut-craft/references/templates/vlog.md) | Travel stories, daily life, behind-the-scenes diaries (dual cold-open archetypes, chapter curation, BGM style matrix) |
| **Brand & Product Promo** | 品牌/产品宣传片 | [`brand-promo.md`](skills/yacut-craft/references/templates/brand-promo.md) | Product launches, commercials, hero brand films |
| **Tutorial & Screencast** | 教程与录屏讲解 | [`tutorial-screencast.md`](skills/yacut-craft/references/templates/tutorial-screencast.md) | Coding/IDE walkthroughs, SaaS & software tutorials (`>= 1080p` UI text clarity & wait/typing speed compression) |
| **Commentary & Recap** | 解说混剪 | [`commentary-recap.md`](skills/yacut-craft/references/templates/commentary-recap.md) | Film/series recaps, game/event breakdowns, highlight essays (tight narration interleaved with un-narrated original-audio peaks & 3-layer ducking) |

---

## Installation & Usage (Install via `YACut-plugin`)

> [!IMPORTANT]
> **Do NOT install or load this repository standalone**: `YACut-craft` defines only editorial methodology, aesthetic guardrails, and genre templates—it **does not include `yacut` CLI command syntax, Draft v1 JSON schema rules, or the YACut Review Deck preview loop**. Loading `YACut-craft` without `YACut-plugin` leaves the agent without execution tooling documentation.

Install **[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin)** directly instead—`YACut-plugin` vendors and bundles the full `YACut-craft` library under `skills/yacut-editor/references/craft/` across both its Git repository and all platform release ZIPs (`yacut-editor-antigravity.zip`, `yacut-editor-doubao.zip`, and `yacut-editor-common.zip`):

- **Multi-Platform Quick Install**: Follow the [`YACut-plugin` Installation Guide](https://github.com/chianghuan/YACut-plugin/blob/main/README.en.md#quick-install-by-platform) (e.g., `npx skills add chianghuan/YACut-plugin` or platform release archives).
- **Purpose of This Repository**: Serves as the upstream editorial craft specification and open contribution hub for community industry templates.

---

## Repository Structure

```text
YACut-craft/
├── LICENSE
├── README.md
├── README.en.md
├── assets/
│   ├── logo.svg
│   ├── wordmark-dark.svg
│   └── wordmark-light.svg
└── skills/
    └── yacut-craft/
        ├── SKILL.md
        └── references/
            ├── aesthetic-guardrails.md
            ├── pacing-and-storyboard.md
            └── templates/
                ├── talking-head.md
                ├── vertical-reel.md
                ├── vlog.md
                ├── brand-promo.md
                ├── tutorial-screencast.md
                └── commentary-recap.md
```

---

## Contributing Industry Templates (PR Guide)

Community PRs for new vertical templates (e.g., *podcast clips*, *game highlights*, *real-estate walkthroughs*, *event recaps*, *e-commerce product cards*, *mini-documentaries*) are very welcome:

1. **Pure Markdown Only**: Add a single self-contained file under `skills/yacut-craft/references/templates/<template-slug>.md` — no binaries, external image hotlinks, or proprietary engine lock-in.
2. **Follow the Standard Template Structure**:
   - **Deliverable Spec**: Aspect ratio, FPS, typical duration, loudness target (LUFS).
   - **Structure & Pacing Breakdown**: Elastic Hook → Body → Payoff/CTA structure separating perceptual micro-bounds from content-/music-driven runtime.
   - **Cut Grammar & Transitions**: Cut types, J/L cuts, B-roll / punch-in, and transition restraint rules.
   - **Audio & Mixing Discipline**: Speech/ambient balance, BGM ducking levels, and SFX restraint.
   - **Visual Layout & Safe Zones**: Typography hierarchy, subtitle placement, and aspect-mismatch fallback (`scale <= 1.8x`).
   - **Genre-Specific Anti-Patterns**: Concrete AI-slop mistakes to avoid.
   - **Elastic Phase Skeleton & Representative Checkpoints**: Duration-agnostic phase/slot skeleton table + 3 representative composition/caption checkpoints.
3. **Register Your Template**: Add a row to the template selection table in `skills/yacut-craft/SKILL.md` and the catalog tables in `README.md` / `README.en.md` (once merged, `YACut-plugin`'s sync/release check bundles it into `yacut-editor` and verifies link coverage).
4. **Stay Lean**: Target ~100–160 lines per template so agents can execute it directly without context bloat.

---

## License (MIT License)

Copyright © 2026 **Jiang Huan**. All rights reserved.

This repository (`YACut-craft` pure-Markdown editorial craft skills and industry templates) is licensed under the **[MIT License](LICENSE)** — free to use, modify, integrate, and redistribute.

> **Ecosystem Licensing Note**: The MIT license applies only to `YACut-craft` itself. The companion rendering engine **[YACut-cli](https://github.com/chianghuan/YACut-cli)** is separately dual-licensed under **GNU AGPLv3 + Commercial License** (`AGPL-3.0-or-later OR LicenseRef-YACut-Commercial`); refer to the `YACut-cli` repository for its exact terms.

---

## Feedback & Contact

- **Bug Reports & Template Ideas**: Open an issue on [GitHub Issues](https://github.com/chianghuan/YACut-craft/issues)
- **Contributing**: The skill set is evolving rapidly during Pre-1.0; please open an issue to discuss new templates or structural changes before submitting large PRs
- **Email**: [jianghuan419@gmail.com](mailto:jianghuan419@gmail.com)
