<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.svg">
    <img alt="YACut Craft" src="./assets/wordmark-light.svg" height="54">
  </picture>
</p>

> Open-source editorial craft, visual taste, pacing grammar, and industry editing templates for AI video-editing agents (Pure-Markdown `agentskills.io` Skill)

[简体中文](./README.md) · **English**

![Status](https://img.shields.io/badge/status-pre--1.0%20WIP-orange)
![Format](https://img.shields.io/badge/format-agentskills.io-blue)
[![License](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

> [!NOTE]
> **Active Pre-1.0 Development**: The pure-Markdown editorial craft skills and industry templates in this repository are ready to use with mainstream AI agents today. When executing local edits with the `YACut` engine, prebuilt `yacut` binaries are still being prepared — you currently need to build [`YACut-cli`](https://github.com/chianghuan/YACut-cli) from source and place `yacut` on `PATH`. Editorial templates and skill layout may continue to evolve based on real-world feedback.

---

## Why YACut Craft?

In AI-assisted video editing, **technical validity (passing schema validation, zero black frames) is necessary but never sufficient**. `YACut Craft` distills real-world editorial judgment, pacing grammar, and visual restraint into structured pure-Markdown skills — preventing blurry 4x vertical crops, cluttered AI-slop effects, unreadable subtitles covering faces or platform UI, and aimless mechanical cuts.

### Three-Repository Architecture

The YACut ecosystem separates **rendering mechanics**, **agent execution**, and **editorial craft** into three independent repositories:

| Repository | Role | License |
| :--- | :--- | :--- |
| **[YACut-cli](https://github.com/chianghuan/YACut-cli)** | Cross-platform C++20 deterministic video/audio/color/GPU rendering engine (`yacut` CLI / SDK) | AGPLv3 / Commercial |
| **[YACut-plugin](https://github.com/chianghuan/YACut-plugin)** | Agent execution skill (`yacut-editor`), Draft v1 schema references, & Review Deck MCP | MIT |
| **[YACut-craft](https://github.com/chianghuan/YACut-craft)** *(this repo)* | Pure-Markdown editorial craft skill (`yacut-craft`): aesthetic guardrails, pacing SOP, & industry templates | **MIT** |

> `YACut-craft` pairs seamlessly with `YACut-plugin` + `YACut-cli`, and also works standalone in **any** AI video-editing workflow.

---

## What's Inside

### 1. Aesthetic Guardrails ([`aesthetic-guardrails.md`](skills/yacut-craft/references/aesthetic-guardrails.md))
- **Aspect-Ratio Integrity**: Enforces a hard `scale <= 1.8x` crop ceiling; when `16:9` or `2.35:1` landscape footage enters a `9:16` vertical canvas, defaults to the **3-Zone Framed Vertical Layout** (uncropped hero shot in the center band, hook title above, captions in the lower safe zone, optional low-opacity atmospheric backdrop) instead of blurry 3x–4x crops that slice off faces.
- **Editorial Restraint (Anti-AI-Slop)**: Defaults to clean hard cuts; requires clear narrative intent for transitions (`cross_dissolve` 300–600 ms); enforces one focal effect at a time; fades opening titles out before major transitions and uses natural `ease_out` / `ease_in` curves.
- **Typography, Color & Safe-Zone Discipline**: 1 neutral primary color (`#FFFFFFFF`) + at most 1 restrained accent; high-contrast legibility pills or thin strokes; strict `9:16` platform UI safe zones (top `>12%`, bottom `>16%`, right `>12%`) and zero face overlap.
- **Honest Conflict Pushback**: Flags real asset/prompt conflicts (aspect-ratio clashes, tonal mismatches, unrelated subtitles, insufficient transition handles) *before* authoring the timeline.
- **Subject-Readability Veto Gates**: Hard pass/fail pre-export visual inspection checklist — never passes an edit merely because pixels are not black.

### 2. Shot Pacing & Standardized Editing SOP ([`pacing-and-storyboard.md`](skills/yacut-craft/references/pacing-and-storyboard.md))
- **Standardized Editing SOP**: Perceive → Classify → Plan Edit Script → Author → Validate → Visual Veto Inspect → Export.
- **Attention Architecture**: **Hook (0–3 s) → Body (escalation & rhythm) → Payoff / CTA**.
- **Cut Grammar**: Hard cuts, action cuts, jump-cut management (B-roll / subtle `1.10x–1.18x` punch-ins), shot-scale progression, and seamless **J-cuts / L-cuts**.
- **Audio-Visual Beat Alignment & Mixing**: Musical transient cutting (0–50 ms anticipation), natural `40–80 ms` speech breath padding with `15–30 ms` micro-fades, smooth BGM ducking (`-24` to `-30 dB` under dialogue), and `-14 LUFS` platform loudness targets.
- **Standard Edit Script Format**: Copy-pasteable Markdown storyboard and timeline table with source handle verification and Step 6 inspection checkpoints.

### 3. Industry Templates Catalog (`skills/yacut-craft/references/templates/`)

| Template | Chinese Scenario | File | Best For |
| :--- | :--- | :--- | :--- |
| **Talking-Head Fast Cut** | 口播快剪 | [`talking-head.md`](skills/yacut-craft/references/templates/talking-head.md) | Knowledge sharing, commentary, tutorials, founder updates |
| **9:16 Vertical Reel** | 9:16 竖屏混剪 | [`vertical-reel.md`](skills/yacut-craft/references/templates/vertical-reel.md) | Douyin / TikTok / Reels / Shorts beat-synced highlights & mixed-aspect montages |
| **Narrative Vlog** | Vlog 叙事 | [`vlog.md`](skills/yacut-craft/references/templates/vlog.md) | Travel stories, daily life, behind-the-scenes diaries with J/L cuts & natural room tone |
| **Brand & Product Promo** | 品牌/产品宣传片 | [`brand-promo.md`](skills/yacut-craft/references/templates/brand-promo.md) | Product launches, SaaS demos, commercials, hero brand films |

---

## Installation

### Option A — Standalone CLI Install (`agentskills.io` compatible)

```bash
npx skills add chianghuan/YACut-craft
```

### Option B — Standalone ZIP / Manual Install

Download `yacut-craft-common.zip` from [`YACut-plugin` Releases](https://github.com/chianghuan/YACut-plugin/releases), or clone this repository and copy `skills/yacut-craft/` into your agent's skills directory (e.g., `.agents/skills/yacut-craft`, `~/.claude/skills/yacut-craft`, or WorkBuddy / Doubao Office skill import).

### Option C — Bundled via `YACut-plugin` (Recommended for YACut Users)

[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin) automatically fetches and bundles this repository via `external-skills.json` into its release packages (`yacut-editor-antigravity.zip`, `yacut-editor-doubao.zip`, and `yacut-editor-common.zip`). Installing `YACut-plugin` gives you `yacut-craft` out of the box.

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
                └── brand-promo.md
```

---

## Contributing Industry Templates (PR Guide)

Community PRs for new vertical templates (e.g., *podcast clips*, *game highlights*, *real-estate walkthroughs*, *event recaps*, *e-commerce product cards*, *mini-documentaries*) are very welcome:

1. **Pure Markdown Only**: Add a single self-contained file under `skills/yacut-craft/references/templates/<template-slug>.md` — no binaries, external image hotlinks, or proprietary engine lock-in.
2. **Follow the Standard Template Structure**:
   - **Deliverable Spec**: Aspect ratio, FPS, typical duration, loudness target (LUFS).
   - **Structure & Pacing Breakdown**: Timestamped Hook → Body → Payoff/CTA beat sheet.
   - **Cut Grammar & Transitions**: Cut types, J/L cuts, B-roll / punch-in, and transition restraint rules.
   - **Audio & Mixing Discipline**: Speech/ambient balance, BGM ducking levels, and SFX restraint.
   - **Visual Layout & Safe Zones**: Typography hierarchy, subtitle placement, and aspect-mismatch fallback (`scale <= 1.8x`).
   - **Genre-Specific Anti-Patterns**: Concrete AI-slop mistakes to avoid.
   - **Edit Script Skeleton & Checkpoints**: Copy-pasteable timeline table + 2–4 Step 6 verification timestamps.
3. **Register Your Template**: Add a row to the template selection table in `skills/yacut-craft/SKILL.md` and the catalog tables in `README.md` / `README.en.md`.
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
