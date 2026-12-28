<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.svg">
    <img alt="YACut Craft" src="./assets/wordmark-light.svg" height="54">
  </picture>
</p>

> 面向 AI 视频剪辑智能体的开源剪辑美学、镜头节奏、标准化 SOP 与行业模板库（Pure-Markdown `agentskills.io` Skill）

**简体中文** · [English](./README.en.md)

![Status](https://img.shields.io/badge/status-pre--1.0%20WIP-orange)
![Format](https://img.shields.io/badge/format-agentskills.io-blue)
[![License](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

> [!NOTE]
> 当前处于 **Pre-1.0 活跃开发阶段**：本仓库纯 Markdown 剪辑技艺与行业模板已可直接接入主流 Agent 使用；若搭配 `YACut` 引擎执行本地剪辑，目前预编译 `yacut` 二进制包仍在准备中，需先从源码编译 [`YACut-cli`](https://github.com/chianghuan/YACut-cli) 并将 `yacut` 加入 `PATH`。同时，行业模板与 Skill 目录结构仍可能随实战反馈持续演进。

---

## 为什么需要 YACut Craft？

在 AI 辅助剪辑中，**“技术合法”（草稿校验通过、无黑帧）只是底线，远不等于“成片好看”**。`YACut Craft` 将真实剪辑师的构图判断、节奏语法与视觉克制沉淀为结构化纯 Markdown 技能，帮助 AI Agent 杜绝强行 4x 裁切导致的糊脸、花哨堆砌的 AI 廉价特效（AI-Slop）、遮挡人脸或平台 UI 的字幕，以及毫无呼吸感的机械拼接。

### 三仓协同架构

YACut 生态将**渲染引擎**、**Agent 执行插件**与**剪辑美学技艺**解耦为三个独立仓库：

| 仓库 | 定位 | 许可证 |
| :--- | :--- | :--- |
| **[YACut-cli](https://github.com/chianghuan/YACut-cli)** | 跨全端 C++20 确定性音视频、色彩管理与 GPU 渲染引擎（`yacut` CLI / SDK） | AGPLv3 / Commercial |
| **[YACut-plugin](https://github.com/chianghuan/YACut-plugin)** | Agent 执行技能（`yacut-editor`）、Draft v1 规范参考与 Review Deck MCP | MIT |
| **[YACut-craft](https://github.com/chianghuan/YACut-craft)** *（本仓库）* | 纯 Markdown 剪辑美学技能（`yacut-craft`）：审美红线、节奏分镜 SOP 与行业模板库 | **MIT** |

> `YACut-craft` 既可与 `YACut-plugin` + `YACut-cli` 深度配合，也可作为独立剪辑技艺 Skill 复用于任意 AI 视频剪辑工作流。

---

## 核心内容

### 1. 剪辑审美与视觉红线（[`aesthetic-guardrails.md`](skills/yacut-craft/references/aesthetic-guardrails.md)）
- **画幅完整性红线**：严格限制裁切放大上限 `scale <= 1.8x`；当 `16:9` / `2.35:1` 横屏素材进入 `9:16` 竖屏画布时，默认采用 **3-Zone 竖屏构图方案**（中间完整无裁切展示主体，上方放标题钩子，下方安全区放字幕，可选底层低透明度氛围背景），杜绝 3x–4x 强行放大裁坏人脸。
- **剪辑克制（Anti-AI-Slop）**：默认使用干净的硬切（Hard Cut）；转场必须有叙事动机（如 `cross_dissolve` 300–600 ms）；同一时刻只保留一个视觉焦点特效；片头标题在主转场前淡出，动效使用 `ease_out` 进场、`ease_in` 出场。
- **排版、配色与安全区纪律**：1 种中性主色（`#FFFFFFFF`）+ 最多 1 种克制点缀色；优先使用高对比度半透底条或细描边；严格避让 `9:16` 平台 UI 区域（顶部 `>12%`、底部 `>16%`、右侧 `>12%`），绝不遮挡人物面部。
- **诚实反馈冲突**：在编写时间线前主动指出真实素材/需求冲突（横竖画幅矛盾、画风割裂、字幕文案不匹配、转场余量不足），而不是强行凑合。
- **主体可读性一票否决门（Veto Gates）**：导出前视觉自检硬标准，绝不以“画面不是全黑”作为通过依据。

### 2. 镜头节奏与标准化剪辑 SOP（[`pacing-and-storyboard.md`](skills/yacut-craft/references/pacing-and-storyboard.md)）
- **标准化剪辑 SOP**：媒体感知（Perceive）→ 题材分类（Classify）→ 剪辑脚本规划（Edit Script）→ 时间线编写（Author）→ 离线校验（Validate）→ 视觉否决自检（Inspect）→ 导出（Export）。
- **注意力结构**：**黄金开场 Hook（0–3 s）→ 主体推进 Body → 情绪收束 / CTA**。
- **剪辑语法**：硬切、动作剪辑、跳切遮盖（B-roll / 1.10x–1.18x 轻度推近）、景别递进，以及自然流畅的 **J-Cut / L-Cut** 声画错位桥接。
- **音画节拍与混音规范**：音乐瞬态卡点（提前 0–50 ms 更有节奏感）、人声保留 `40–80 ms` 自然气口与 `15–30 ms` 微淡入淡出、人声下 BGM 自动避让（`-24` 至 `-30 dB`）与 `-14 LUFS` 平台响度目标。
- **标准 Edit Script 模板**：可直接复用的 Markdown 分镜与时间线表格，内置源素材余量（Handle）核算与关键帧抽检时间点。

### 3. 行业模板目录（`skills/yacut-craft/references/templates/`）

| 行业模板 | 英文标识 | 文档 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **口播快剪** | Talking-Head Fast Cut | [`talking-head.md`](skills/yacut-craft/references/templates/talking-head.md) | 知识科普、观点口播、教程讲解、创始人更新 |
| **9:16 竖屏混剪** | 9:16 Vertical Reel | [`vertical-reel.md`](skills/yacut-craft/references/templates/vertical-reel.md) | 抖音 / TikTok / Reels / Shorts 卡点混剪与多画幅素材混排 |
| **Vlog 叙事** | Narrative Vlog | [`vlog.md`](skills/yacut-craft/references/templates/vlog.md) | 旅行记录、日常故事、幕后花絮（保留自然气口、环境声与 J/L-Cut） |
| **品牌/产品宣传片** | Brand & Product Promo | [`brand-promo.md`](skills/yacut-craft/references/templates/brand-promo.md) | 产品发布、SaaS 演示、商业广告与品牌形象片 |

---

## 安装方式

### 方式一：独立命令行安装（`agentskills.io` 标准）

```bash
npx skills add chianghuan/YACut-craft
```

### 方式二：独立 ZIP / 手动导入

从 [`YACut-plugin` Releases](https://github.com/chianghuan/YACut-plugin/releases) 下载 `yacut-craft-common.zip`，或克隆本仓库并将 `skills/yacut-craft/` 复制到对应 Agent 的技能目录（如 `.agents/skills/yacut-craft`、`~/.claude/skills/yacut-craft`，或 WorkBuddy / 豆包办公技能导入入口）。

### 方式三：随 `YACut-plugin` 一体化打包安装（推荐 YACut 用户）

[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin) 已通过 `external-skills.json` 自动拉取并打包本仓库到全部发行包中（`yacut-editor-antigravity.zip`、`yacut-editor-doubao.zip` 与 `yacut-editor-common.zip`）。安装 `YACut-plugin` 即可开箱获得完整的 `yacut-craft` 剪辑技艺与行业模板。

---

## 仓库目录结构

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

## 贡献行业模板指南（PR Guide）

欢迎社区提交新的垂直行业剪辑模板（如*播客切片*、*游戏高光*、*探店/房产漫游*、*活动回顾*、*电商带货卡片*、*微型纪录片*等）：

1. **纯 Markdown 交付**：在 `skills/yacut-craft/references/templates/<template-slug>.md` 新增单一自包含文件，不引入二进制资产、外部图床或专有引擎绑定。
2. **遵循标准模板结构**：
   - **交付规格（Deliverable Spec）**：画幅比例、帧率、典型时长、响度目标（LUFS）。
   - **结构与节奏拆解**：带时间窗口的 Hook → Body → Payoff/CTA 节拍表。
   - **剪辑与转场语法**：切点类型、J/L-Cut、B-roll / 推近与转场克制规则。
   - **音频与混音纪律**：人声/环境声平衡、BGM 避让层级与音效克制原则。
   - **视觉排版与安全区**：字体层级、字幕位置与横竖画幅冲突回落方案（遵守 `scale <= 1.8x`）。
   - **题材专属避坑清单**：该行业常见的 AI-Slop 误区。
   - **Edit Script 骨架与抽检点**：可复用时间线表格 + 2–4 个 Step 6 视觉自检时间戳。
3. **注册模板入口**：在 `skills/yacut-craft/SKILL.md` 的模板选择表和本 `README.md` 的行业模板目录中补充对应条目。
4. **保持精炼**：单份模板控制在 ~100–160 行，面向 Agent 可直接执行。

---

## 许可证（MIT License）

Copyright © 2026 **Jiang Huan**. All rights reserved.

本仓库（`YACut-craft` 纯 Markdown 剪辑技艺与行业模板）采用 **[MIT License](LICENSE)** 开源，可自由使用、修改、集成与分发。

> **生态许可说明**：本仓库的 MIT 许可仅涵盖 `YACut-craft` 自身内容；配套底层渲染引擎 **[YACut-cli](https://github.com/chianghuan/YACut-cli)** 采用独立的 **GNU AGPLv3 + 商业授权**双重许可（`AGPL-3.0-or-later OR LicenseRef-YACut-Commercial`），具体条款请以 `YACut-cli` 仓库为准。

---

## 反馈与联系

- **问题反馈与模板建议**：欢迎提交 [GitHub Issues](https://github.com/chianghuan/YACut-craft/issues)
- **参与贡献**：项目当前处于 Pre-1.0 快速演进期，建议先通过 Issue 讨论新模板或规范方案后再提交较大规模 PR
- **反馈邮箱**：[jianghuan419@gmail.com](mailto:jianghuan419@gmail.com)
