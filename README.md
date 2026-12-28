<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.svg">
    <img alt="YACut Craft" src="./assets/wordmark-light.svg" height="54">
  </picture>
</p>

**Open-source editorial craft, visual taste, pacing grammar, and industry editing templates for AI video-editing agents.**

**面向 AI 视频剪辑智能体的开源剪辑美学、镜头节奏、标准化 SOP 与行业模板库。**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agent Skills Spec](https://img.shields.io/badge/agentskills.io-v1-brightgreen.svg)](https://agentskills.io)

---

## Positioning in the YACut Ecosystem | 生态定位

YACut separates **rendering mechanics**, **agent execution**, and **editorial craft** into three clean repositories:

| Repository | Role | License |
| :--- | :--- | :--- |
| **[YACut-cli](https://github.com/chianghuan/YACut-cli)** | Deterministic C++ multi-track video/audio/color/GPU rendering engine (`yacut` CLI) | Commercial / GPL |
| **[YACut-plugin](https://github.com/chianghuan/YACut-plugin)** | Agent execution skill (`yacut-editor`), Draft v1 schema references, & Review Deck MCP | MIT |
| **[YACut-craft](https://github.com/chianghuan/YACut-craft)** *(this repo)* | Pure-Markdown editorial craft skill (`yacut-craft`): aesthetic guardrails, pacing SOP, & industry templates | **MIT** |

> **Why a standalone craft repo?**
> Technical validity (no black frames, schema passes) is necessary but never sufficient. `YACut-craft` encodes real-world editorial judgment—preventing blurry 4x vertical crops, cluttered AI-slop effects, unreadable subtitles, and aimless pacing—and works both with **YACut** and with **any** AI video-editing workflow.

---

## What's Inside | 核心内容

### 1. Aesthetic Guardrails (`aesthetic-guardrails.md`)
- **Aspect-Ratio Integrity**: Hard `scale <= 1.8x` crop ceiling and the **3-Zone Framed Vertical Layout** for placing `16:9` / `2.35:1` footage cleanly inside `9:16` canvases without slicing off faces.
- **Anti-AI-Slop Restraint**: Default to clean hard cuts, intentional transitions (`cross_dissolve` 300–600 ms), one focal effect at a time, and natural `ease_out` / `ease_in` title motion.
- **Typography, Color & Safe-Zone Discipline**: 1 neutral + at most 1 restrained accent color, high-contrast legibility pills/thin strokes, and strict `9:16` platform safe zones (top `>12%`, bottom `>16%`, right `>12%`).
- **Honest Conflict Pushback**: Flag asset/prompt mismatches (aspect conflicts, clashing tones, unrelated subtitles) *before* authoring the timeline.
- **Subject-Readability Veto Gates**: Hard pass/fail visual inspection checklist before export.

### 2. Shot Pacing & Standardized Editing SOP (`pacing-and-storyboard.md`)
- **Standardized Editing SOP**: Perceive → Classify → Plan Edit Script → Author → Validate → Visual Veto Inspect → Export.
- **Hook → Body → CTA** attention structure.
- **Cut Grammar**: Hard cuts, action cuts, J-cuts & L-cuts, B-roll & subtle punch-in jump-cut coverage.
- **Audio-Visual Beat Alignment**: Musical transient cutting, natural speech breath padding (`40–80 ms`), and BGM ducking discipline.
- **Standard Edit Script Format**: Copy-pasteable Markdown storyboard & timeline table with source handle verification and inspection checkpoints.

### 3. Industry Templates Catalog (`references/templates/`) | 行业模板目录

| Template | 中文场景 | File | Best For |
| :--- | :--- | :--- | :--- |
| **Talking-Head Fast Cut** | 口播快剪 | [`talking-head.md`](skills/yacut-craft/references/templates/talking-head.md) | Knowledge sharing, commentary, tutorials, founder updates |
| **9:16 Vertical Reel** | 9:16 竖屏混剪 | [`vertical-reel.md`](skills/yacut-craft/references/templates/vertical-reel.md) | Douyin / TikTok / Reels / Shorts beat-synced highlights & mixed-aspect montages |
| **Narrative Vlog** | Vlog 叙事 | [`vlog.md`](skills/yacut-craft/references/templates/vlog.md) | Travel, daily life, behind-the-scenes stories with J/L cuts & natural atmosphere |
| **Brand / Product Promo** | 品牌/产品宣传片 | [`brand-promo.md`](skills/yacut-craft/references/templates/brand-promo.md) | Product launches, SaaS demos, commercials, hero brand films |

---

## Installation | 安装方式

### Option A — Standalone CLI Install (`agentskills.io` compatible)

```bash
npx skills add chianghuan/YACut-craft
```

### Option B — Standalone ZIP / Manual Install

1. Download `yacut-craft-common.zip` from the latest [YACut-plugin Releases](https://github.com/chianghuan/YACut-plugin/releases), **or** clone this repo and copy `skills/yacut-craft/` into your agent's skills directory (e.g., `.agents/skills/yacut-craft`, `~/.claude/skills/yacut-craft`, or WorkBuddy / Doubao skill import).

### Option C — Bundled via `YACut-plugin` (Recommended for YACut Users)

`YACut-plugin` automatically bundles `YACut-craft` via `external-skills.json` into its release packages (`yacut-editor-antigravity.zip`, `yacut-editor-doubao.zip`, and `yacut-editor-common.zip`). If you install `YACut-plugin`, you already have `yacut-craft` out of the box.

---

## Repository Structure | 目录结构

```text
YACut-craft/
├── LICENSE
├── README.md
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

## Contributing New Industry Templates | 贡献行业模板指南

Community PRs for new vertical templates (e.g., *podcast clips*, *game highlights*, *real-estate walkthroughs*, *event recaps*, *e-commerce product cards*, *documentary shorts*) are very welcome!

### Template PR Checklist
1. **Pure Markdown only**: Add a single self-contained file under `skills/yacut-craft/references/templates/<template-slug>.md`. No binaries, no external image hotlinks, no proprietary engine lock-in.
2. **Follow the standard template structure**:
   - **Target Spec**: Aspect ratio, FPS, typical duration, loudness target (LUFS).
   - **Structure & Pacing Breakdown**: Timestamped beat sheet (Hook → Body → Payoff/CTA).
   - **Editorial & Cut Grammar**: Cut types, J/L cuts, B-roll / punch-in / transition rules.
   - **Audio & Mixing Discipline**: Speech/ambient balance, BGM ducking, SFX restraint.
   - **Visual Layout & Safe Zones**: Typography hierarchy, subtitle placement, and aspect-mismatch fallback (respecting `scale <= 1.8x`).
   - **Genre-Specific Anti-Patterns**: Concrete AI-slop mistakes to avoid.
   - **Edit Script Skeleton & Inspection Checkpoints**: Copy-pasteable timeline table + 2–4 Step 6 verification timestamps.
3. **Register your template**:
   - Add a row to the **Template Selection** table in `skills/yacut-craft/SKILL.md`.
   - Add a row to the **Industry Templates Catalog** table in `README.md`.
4. **Stay lean**: Keep each template concise, actionable, and grounded in real editing craft (~100–160 lines).

---

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Jiang Huan.
