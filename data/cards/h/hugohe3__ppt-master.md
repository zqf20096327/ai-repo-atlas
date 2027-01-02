# hugohe3/ppt-master

⭐ 87,939 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hugohe3/ppt-master) · [官网](https://hugohe3.github.io/ppt-master-examples/) · 个人维护 · 中文 README

**在任意 AI Agent 工具中将文档或主题生成原生可编辑 PPTX 的工作流**

以本地工作流（skill）形式运行在具备 Agent 能力的 AI 工具内：输入主题或源文件（PDF/DOCX/网页），Agent 直接手写原生 SVG 幻灯片，配合本地 Python 工具做文本测量、图表/表格生成与渲染校验，导出可在 PowerPoint 中继续编辑的原生 .pptx（含主题、母版、原生形状、数据图表、公式与动画旁白）。默认 Quick Mode 一次完成，可选 Guided Mode 先确认约束。数据本地处理，无平台锁定；安装仅需 Python 3.10–3.14 与一行 pip 依赖。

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

- 生成原生 PowerPoint 对象：形状、数据图表/表格、OMML 公式、OOXML 动画与旁白
- 在任意 Agent 工具内运行，支持自带模型（DeepSeek、Kimi、Gemini、GPT、Claude）
- 可借用现有 PPTX/PDF/图片的风格与版式，或填充已有 .pptx 保留设计
- 本地流水线，数据留在本机；含渲染预览校验步骤

## 适用场景

- 把 PDF 或 DOCX 报告转成可继续编辑的汇报 PPT
- 用现有 PPTX 模板风格生成新演示文稿
- 为成品幻灯片补充原生切换、动画与语音旁白
- 为品牌构建可复用的样式/版式工作区

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: # PPT Master — AI generates native PowerPoint from any document
> L51: > **Editable is already table stakes — what sets PPT Master apart is native depth.** It delivers a real PowerPoint:
> L86: It runs as a workflow ("skill") inside any agent-capable AI tool. Ask in chat — "make a deck from this PDF" — and *

## 星数曲线

```mermaid
xychart-beta
    title "hugohe3/ppt-master 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81314 --> 88541
    line [81916, 82178, 82398, 82576, 82764, 83083, 83594, 83867, 84039, 84206, 84457, 84788, 84965, 85314, 85498, 85649, 85808, 86049, 86285, 86519, 86731, 86885, 87029, 87217, 87798, 87939, 87939]
```

2026-12-03 81,916 → 2027-01-02 87,939（+6,023）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6aa2f75b4f17` · [字段定义](../../DATASET.md)*
