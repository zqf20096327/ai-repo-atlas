# Poetrynan/ZettleAgent

⭐ 91 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Poetrynan/ZettleAgent) · [官网](https://poetrynan.github.io/zettelagent.org/) · 个人维护 · 中文 README

**本地优先的 AI 卡片笔记工作台：检索、图谱、Canvas 一体**

基于 Tauri 2 + React 19 + Rust 的桌面知识管理应用，将 Markdown 笔记库、FTS5 + 768 维 Jina 嵌入 + BCE 重排的混合检索、知识图谱、无限 Canvas 与 FSRS 间隔重复整合于一个工作台。AI Agent 支持带检索上下文的问答、诊断与笔记自动整理，修改经权限检查、预览、变更历史与撤销机制审核。笔记、搜索数据库与内嵌嵌入/OCR 处理保持本地；聊天与整理需自行接入本地或云端模型（应用不内置聊天模型）。提供 Windows/macOS/Linux 安装包并可源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：FTS5 关键词 + 本地 768 维 Jina 嵌入 + 图信号 + BCE 重排
- Agent 修改经权限检查、预览与可撤销的变更历史管理
- 兼容 Obsidian `.canvas` 文件，支持繁简中文匹配与 `.zettelignore`
- FSRS-4.5 间隔重复复习调度

## 适用场景

- 用本地 Markdown 文件夹管理卡片笔记与反向链接
- 接入本地或云端模型对笔记库进行问答与自动整理
- 在无限 Canvas 与知识图谱上梳理想法关联
- 用间隔重复复习笔记内容

## 场景标签

`知识库管理` `知识图谱` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L5: ### A local-first AI Agent / IDE for knowledge management
> L9: ZettelAgent brings notes, retrieval, a knowledge graph, an infinite canvas, and spaced repetition into one desktop w
> L34: |**Agent and knowledge center**|Ask questions with retrieved context; inspect proposed changes, memories, tasks, an

## 星数曲线

```mermaid
xychart-beta
    title "Poetrynan/ZettleAgent 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-16", "2026-11-18", "2026-12-07"]
    y-axis "stars" 88 --> 92
    line [89, 90, 91, 91]
```

2026-11-07 89 → 2026-12-07 91（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `3a0741afb88e` · [字段定义](../../DATASET.md)*
