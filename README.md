<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wordmark-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="./assets/wordmark-light.png">
    <img alt="YACut Craft" src="./assets/wordmark-light.png" height="54">
  </picture>
</p>

> 面向 AI 视频剪辑智能体的开源剪辑美学、镜头节奏、标准化 SOP 与行业模板上游源仓（内置合入 [`YACut-plugin`](https://github.com/chianghuan/YACut-plugin) 一体化分发）

**简体中文** · [English](./README.en.md)

![Status](https://img.shields.io/badge/status-pre--1.0%20WIP-orange)
![Format](https://img.shields.io/badge/format-Pure%20Markdown-blue)
[![License](https://img.shields.io/badge/license-MIT-informational)](LICENSE)

> [!NOTE]
> 当前处于 **Pre-1.0 活跃开发阶段**：本仓库维护纯 Markdown 剪辑美学规范与行业模板，并自动内置合入 **[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin)**（`yacut-editor` 技能的 `references/craft/` 目录）面向主流 Agent 一体化分发；底层预编译 `yacut` 二进制包仍在准备中，现阶段需先从源码编译 [`YACut-cli`](https://github.com/chianghuan/YACut-cli) 并将 `yacut` 加入 `PATH`。

---

## 为什么需要 YACut Craft？

在 AI 辅助剪辑中，**“技术合法”（草稿校验通过、无黑帧）只是底线，远不等于“成片好看”**。`YACut Craft` 将真实剪辑师的构图判断、节奏语法与视觉克制沉淀为结构化纯 Markdown 技能，帮助 AI Agent 杜绝强行 4x 裁切导致的糊脸、花哨堆砌的 AI 廉价特效（AI-Slop）、遮挡人脸或平台 UI 的字幕，以及毫无呼吸感的机械拼接。

### 三仓协同架构

YACut 生态将**渲染引擎**、**Agent 执行插件**与**剪辑美学技艺**解耦为三个独立仓库：

| 仓库 | 定位 | 许可证 |
| :--- | :--- | :--- |
| **[YACut-cli](https://github.com/chianghuan/YACut-cli)** | 跨全端 C++20 确定性音视频、色彩管理与 GPU 渲染引擎（`yacut` CLI / SDK） | AGPLv3 / Commercial |
| **[YACut-plugin](https://github.com/chianghuan/YACut-plugin)** | Agent 统一入口技能（`yacut-editor`，内置 `references/craft/`）、Draft v1 规范参考与 Review Deck MCP | MIT |
| **[YACut-craft](https://github.com/chianghuan/YACut-craft)** *（本仓库）* | 纯 Markdown 剪辑美学与行业模板上游源仓：审美红线、快慢分流导演 SOP 与 6 套行业模板（自动合入 `YACut-plugin` 分发） | **MIT** |

---

## 核心内容

### 1. 剪辑审美与视觉红线（[`aesthetic-guardrails.md`](skills/yacut-craft/references/aesthetic-guardrails.md)）
- **双向画幅完整性与清晰度红线**：严格限制裁切放大上限 `scale <= 1.8x`；`16:9` / `2.35:1` 横屏入 `9:16` 竖屏默认采用 **3-Zone 竖屏构图方案**；`16:9` 横屏成片混入零星 `9:16` 竖屏手机素材时，快切蒙太奇优先剔除异构画幅，核心叙事素材采用双联/三联分屏或暗化氛围底衬（拒绝裸黑边与 3x 强裁）；录屏/高密度文字画面全程锁定 `>= 1080p` 清晰度。
- **剪辑克制与动态 `.yafx` 转场体系（Anti-AI-Slop）**：默认使用干净的硬切（Hard Cut）；所有转场（含 `cross_dissolve.yafx`）均为可扩展 `.yafx` 包而非固定枚举——Agent 可按镜头运动方向、色调与叙事动机选择合适的已有 `.yafx` 转场，或在剪辑时**按需动态生成定制 `.yafx` 转场**，并保持整片 1–2 种统一的转场视觉语言；章节标题直接叠加于建立镜头画面上（拒绝生硬死板的全黑底标题卡）；同一时刻只保留一个视觉焦点特效；片头标题在主转场前淡出，动效使用 `ease_out` 进场、`ease_in` 出场。
- **排版、配色与安全区纪律**：1 种中性主色（`#FFFFFFFF`）+ 最多 1 种克制点缀色；优先使用高对比度半透底条或细描边；严格避让 `9:16` 平台 UI 区域（顶部 `>12%`、底部 `>16%`、右侧 `>12%`），绝不遮挡人物面部或录屏操作焦点。
- **诚实反馈冲突与零脑补红线**：在编写时间线前主动指出真实素材/需求冲突；无台词旁注只写肉眼可见事实，严禁替用户编造未说出口的心理、情节或假数据（演示占位标“示意”）。
- **代表性构图一票否决门（Veto Gates）**：通过 1 张概览网格 + 1–3 张代表性内容定妆帧审查主体清晰度、人脸/UI 遮挡、字幕对比度与影调连续性，绝不以“画面不是全黑”作为通过依据。

### 2. 快慢通道分流与剪前六步导演漏斗（[`pacing-and-storyboard.md`](skills/yacut-craft/references/pacing-and-storyboard.md)）
- **快慢双通道自适应**：源素材 `<= 3` 段、总原始时长 `<= 3 分钟` 且诉求明确时走 **Fast-Path 轻量快通道**（5–8 行微型计划直达初剪预览）；多素材、长素材或开放式创作走**完整六步导演漏斗**。
- **先文本/ASR 初筛，后按需看图**：先批量扫元数据与音频信号，优先复用外挂字幕或提取轻量音频交由大模型生成**逐字词级（Word-Level）字幕**，在纯文本层完成废片/口令/NG 去重初筛，再对入围镜头采样视觉网格图并完成角色定级（`Hero / A-roll / B-roll / Reject`）→ **主题推测 → 确定调性 → 素材精选 → 定故事线（不可打乱因果测试 + 同场景聚合）→ 定节奏编排**。
- **语音防截断与段落级平稳混音**：统一区分波形直切留白（`40–80 ms`）与逐字词 ASR 留白（前 `80–120 ms` / 后 `150–220 ms`）及 `15–30 ms` 微淡入淡出；口播片段按实测 LUFS 公式配平增益，BGM 采用段落级两档平稳线性包络（拒绝逐句过山车关键帧），并在交付时默认停靠交互审片台（不自动直接导出）。
- **标准 Edit Script 模板**：可直接复用的 Markdown 分镜与时间线表格，内置压缩比、源素材余量（Handle）核算与关键帧抽检时间点。

### 3. 行业模板目录（`skills/yacut-craft/references/templates/`）

| 行业模板 | 英文标识 | 文档 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **口播快剪** | Talking-Head Fast Cut | [`talking-head.md`](skills/yacut-craft/references/templates/talking-head.md) | 知识科普、观点口播、评论解读、创始人更新 |
| **9:16 竖屏混剪** | 9:16 Vertical Reel | [`vertical-reel.md`](skills/yacut-craft/references/templates/vertical-reel.md) | 抖音 / TikTok / Reels / Shorts 卡点混剪与多画幅素材混排 |
| **Vlog 叙事** | Narrative Vlog | [`vlog.md`](skills/yacut-craft/references/templates/vlog.md) | 旅行记录、日常故事、幕后花絮（双片头范式、反流水账章节、环境声与 BGM 风格映射） |
| **品牌/产品宣传片** | Brand & Product Promo | [`brand-promo.md`](skills/yacut-craft/references/templates/brand-promo.md) | 产品发布、商业广告与品牌形象片 |
| **教程与录屏讲解** | Tutorial & Screencast | [`tutorial-screencast.md`](skills/yacut-craft/references/templates/tutorial-screencast.md) | 编程/IDE 实操、软件 SaaS 教学、工作流演示（`>= 1080p` 字体锐度保护与等待段倍速压缩） |
| **解说混剪** | Commentary & Recap | [`commentary-recap.md`](skills/yacut-craft/references/templates/commentary-recap.md) | 影视/剧集解说、游戏/赛事复盘、发布会/新闻混剪（解说旁白与原声情绪爆点交替留白 + 三层混音闪避） |

---

## 安装与使用（请通过 `YACut-plugin` 一体化安装）

> [!IMPORTANT]
> **不建议单独安装或独立使用本仓库**：`YACut-craft` 仅定义导演分镜、剪辑审美与行业模板，**不包含 `yacut` CLI 工具调用指令、Draft v1 JSON Schema 规范及 YACut Review Deck 交互审片台闭环**。单独加载本仓会导致 Agent 缺少执行工具文档而无法正确驱动 `YACut`（或误退回脆弱的 `ffmpeg` 拼接）。

请直接安装 **[`YACut-plugin`](https://github.com/chianghuan/YACut-plugin)**——`YACut-plugin` 已在源码与全部平台发行包（`skills/yacut-editor/references/craft/`）中完整内置了本仓库内容，一次安装即可开箱获得全套 CLI 工具流、Review Deck 审片台与 `YACut-craft` 剪辑美学/行业模板：

- **通用 CLI / 主流 Agent 一键安装**：详见 [`YACut-plugin` 各平台安装指南](https://github.com/chianghuan/YACut-plugin#%E5%90%84%E5%B9%B3%E5%8F%B0%E5%BF%AB%E9%80%9F%E5%AE%89%E8%A3%85)（例如 `npx skills add chianghuan/YACut-plugin`，或下载 `yacut-editor-antigravity.zip` / `yacut-editor-doubao.zip` / `yacut-editor-common.zip`）。
- **本仓库用途**：专供剪辑方法论独立演进、审美规则审阅以及社区贡献新的垂直行业模板 PR。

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
                ├── brand-promo.md
                ├── tutorial-screencast.md
                └── commentary-recap.md
```

---

## 贡献行业模板指南（PR Guide）

欢迎社区提交新的垂直行业剪辑模板（如*播客切片*、*游戏高光*、*探店/房产漫游*、*活动回顾*、*电商带货卡片*、*微型纪录片*等）：

1. **纯 Markdown 交付**：在 `skills/yacut-craft/references/templates/<template-slug>.md` 新增单一自包含文件，不引入二进制资产、外部图床或专有引擎绑定。
2. **遵循标准模板结构**：
   - **交付规格（Deliverable Spec）**：画幅比例、帧率、典型时长、响度目标（LUFS）。
   - **结构与节奏拆解**：区分生理感知边界与内容/音乐驱动弹性片长的 Hook → Body → Payoff/CTA 结构拆解。
   - **剪辑与转场语法**：切点类型、J/L-Cut、B-roll / 推近与转场克制规则。
   - **音频与混音纪律**：人声/环境声平衡、BGM 避让层级与音效克制原则。
   - **视觉排版与安全区**：字体层级、字幕位置与横竖画幅冲突回落方案（遵守 `scale <= 1.8x`）。
   - **题材专属避坑清单**：该行业常见的 AI-Slop 误区。
   - **弹性分幕骨架与代表性定妆抽检点**：不写死绝对总时长的分幕槽位骨架表（避免数字锚定）+ 3 个代表性构图/字幕自检点。
3. **注册模板入口**：在 `skills/yacut-craft/SKILL.md` 的模板选择表和 `README.md` / `README.en.md` 的行业模板目录中补充对应条目（合入后由 `YACut-plugin` 同步脚本自动纳入 `yacut-editor` 技能并校验链接完整性）。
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
