# dralkh/seerai

⭐ 100 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dralkh/seerai) · 个人维护

**Zotero AI 科研助手插件：对话文献库、RAG 检索与系统综述**

面向 Zotero 8–11 的插件，把 AI 对话、语义检索、结构化数据抽取与系统综述流程嵌入文献管理中。核心机制包括：按笔记→PDF索引→OCR 的上下文优先级组织对话，RAG 分块+向量索引支持整库预索引，聚合 11 个学术检索源并做去重与排序融合；Agent 可调用约 148 个技能包操作文献库、笔记与工作区文件；系统综述模块覆盖协议构建、PRISMA 流程、筛选与荟萃分析。安装方式为下载 .xpi 或源码构建，API key 由用户自备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 语义检索：分块、向量索引、支持整库批量预索引
- 一次并发检索 11 个学术源（Semantic Scholar、arXiv、PubMed 等）并去重排序
- Agent 工具集可操作 Zotero 条目、笔记、工作区文件与 Git 仓库
- 系统综述：PICO 等协议框架、PRISMA 图、AI 辅助筛选与荟萃分析

## 适用场景

- 在 Zotero 里直接向文献库提问并生成带引用格式的回答
- 文献综述时跨 arXiv/PubMed 等多个来源统一检索并去重
- 做系统综述时管理筛选决策、PRISMA 流程与数据抽取
- 对扫描版 PDF 自动 OCR 并纳入对话上下文

## 场景标签

`RAG` `文档问答` `科研工具` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L19: **seerai** is an intelligent research assistant plugin for Zotero 8–11 that integrates AI-powered chat, advanced se
> L68: - **RAG (Retrieval-Augmented Generation)**: Per-context embeddings with chunking, vector store, and semantic retrie
> L103:  - **Skills Tool**: Discover and load on-demand instructions from a bundled library of ~148 agent skills.

## 星数曲线

```mermaid
xychart-beta
    title "dralkh/seerai 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-17", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 96 --> 101
    line [97, 98, 99, 100, 100]
```

2026-12-03 97 → 2027-01-01 100（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `898f537a96b9` · [字段定义](../../DATASET.md)*
