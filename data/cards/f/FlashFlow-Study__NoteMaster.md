# FlashFlow-Study/NoteMaster

⭐ 39 · JavaScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/FlashFlow-Study/NoteMaster) · [官网](https://notemaster.flashflowstudy.com) · 组织维护

**学生用 AI 把 PDF/链接/笔记变成带引用答案与学习资料**

NoteMaster 是一个面向学习者的网页应用：用户添加 PDF、链接或粘贴文本作为资料源，系统将文本切块存储（保留标题），问答仅基于这些块生成并附引用指向原文段落；同一资料源可生成学习指南、抽认卡、测验、FAQ、时间线、简报与音频概览等产物，产物逐个生成并缓存，可保存为笔记。技术栈为 React/Vite 前端加 Base44 后端实体与服务函数，部署在 Base44。成本控制上每产物一次模型调用、只发送相关段落、设每日生成上限。未提供自部署安装说明，需使用托管站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 仅基于用户自有资料作答，每个结论附带指向原文段落的引用
- 同一资料源可生成学习指南、抽认卡、测验、FAQ、时间线、简报、音频概览
- 成本控制：每产物一次带 JSON schema 的模型调用、每日生成上限、60 秒内重复请求复用结果
- 默认私有：笔记本不公开列出，分享需显式邀请

## 适用场景

- 把课程 PDF 和笔记整理成抽认卡与测验复习
- 针对自己的资料提问并获得带引用的回答
- 为学习材料生成音频概览随时听

## 场景标签

`文档问答` `知识库管理` · 领域:知识与检索

## 证据(README 行号)

> L16: Turn your PDFs, links and notes into cited answers, study guides, flashcards, quizzes and audio walkthroughs.
> L23: - Ask questions that are answered only from your own material, with citations that point at the passage used
> L48: - Base44 backend: entities (Notebook, Source, Note, Message, Artifact) plus server functions

## 星数曲线

```mermaid
xychart-beta
    title "FlashFlow-Study/NoteMaster 星数(近 7 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-28", "2027-01-02"]
    y-axis "stars" 10 --> 41
    line [12, 37, 38, 37, 38, 39, 39]
```

2026-12-14 12 → 2027-01-02 39（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `6229c2cc524f` · [字段定义](../../DATASET.md)*
