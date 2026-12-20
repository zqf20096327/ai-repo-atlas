# Yang1Bai/nature-paper-hub

⭐ 23 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/Yang1Bai/nature-paper-hub) · 个人维护 · 中文 README

**面向顶刊投稿研究者的全流程 AI 论文写作 agent 套件**

一套以 Claude Code / Codex / OpenClaw 技能形式安装的写作 agent 集合，包含主入口 nature-paper-hub（12 阶段对话路由）与 6 个子技能，覆盖选刊、文献调研、起草、CSV/Excel 自动生图、CrossRef 引用核验与撤稿检查、模拟审稿、审稿回复，输出 LaTeX/Overleaf、Word 与 PPTX。开箱无需 API key，可选 LITREVIEW_API 接入私有文献库，内置 485 篇清洗文献索引用于风格锚定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 阶段全流程对话路由 + 7 个专家 agent 模拟审稿
- CrossRef 实时核验与 RetractionWatch 撤稿检查
- CSV/Excel 自动生成 matplotlib/R 图表
- 19 个目标期刊的格式约束（字数/图数/引用数）索引

## 适用场景

- 为 Nature 系列等顶刊投稿生成符合各刊格式约束的稿件
- 投稿前用模拟审稿和完整性检查自查稿件
- 从 CSV/Excel 数据一键生成投稿级图表
- 把论文转成中文/双语 PPT 用于答辩或报告

## 场景标签

`编码 Agent` `科研工具` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L19: `top-journal-paper-hub` 是一套面向顶级期刊投稿的全流程 AI 写作 agent，覆盖从**选刊、文献调研、论文起草、图表生成、引用核验、投稿前模拟审稿、投稿前检查，到审稿意见回复**的完整链路。
> L21: 支持 **OpenClaw、Claude Code、Codex** 三种平台，输出格式支持 **LaTeX（Overleaf）和 Word（.docx）**，并内置 CSV/Excel 自动生图、CrossRef 实时引用核验、个

## 星数曲线

```mermaid
xychart-beta
    title "Yang1Bai/nature-paper-hub 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-12-02", "2026-12-18", "2026-12-20"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-21 20 → 2026-12-20 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ca737d560cb` · [字段定义](../../DATASET.md)*
