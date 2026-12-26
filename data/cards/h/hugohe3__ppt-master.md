# hugohe3/ppt-master

⭐ 86,885 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**给需要做 PPT 的用户：AI 从文档生成原生可编辑 PowerPoint**

以本地工作流（skill）形式运行于任何具备 agent 能力的 AI 工具中：输入主题或 PDF/DOCX/网页等源文件，本地 Python 幻灯片引擎分析素材、逐页生成并渲染校验，导出可在 PowerPoint 中继续编辑的原生 .pptx（主题母版、原生形状、数据图表/表格、OMML 公式、OOXML 动画）。支持按 1–N 个参考 .pptx 匹配风格、向现有 .pptx 填充新内容、依据演讲者备注生成旁白。默认一键生成（Quick Mode），可选约束确认（Guided Mode）。需自装 Python 3.10–3.14，成本为模型调用费用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 36,25 位贡献者
- 涨星:近 1 天 **+511**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 生成原生可编辑 PPTX：形状手柄、母版布局、数据图表与 OMML 公式
- 本地 Python 引擎含 39 种数据图表/信息图/地图生成器与草稿渲染校验
- 支持自有 .pptx 模板匹配、旧稿填充与转场/动画/旁白添加
- 数据与流水线本地运行，可自带任意 agent 工具与模型

## 适用场景

- 从 PDF 或 DOCX 研究报告直接生成可继续编辑的演示文稿
- 按已有 .pptx 模板风格产出新幻灯片而不混入旧内容
- 为已完成的幻灯片批量添加转场、动画和旁白
- 在本地环境下生成含 Excel 数据图表的汇报 PPT

## 场景标签

 · 领域:办公自动化/演示文稿生成

## 证据(README 行号)

> L48: > **Editable is already table stakes — what sets PPT Master apart is native depth.** It delivers a real PowerPoint:
> L83: In practice, it runs as a workflow ("skill") inside any agent-capable AI tool: ask in chat — "make a deck from this
> L91: - **No platform lock-in** — bring your own agent and model. DeepSeek, Kimi, Gemini, GPT, and Claude all work, from 

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 79858 --> 87523
    line [80496, 80773, 80964, 81188, 81498, 81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649, 85808, 86049, 86285, 86519, 86731, 86885]
```

2026-11-27 80,496 → 2026-12-26 86,885（+6,389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `baa66c0ad464` · [字段定义](../../DATASET.md)*
