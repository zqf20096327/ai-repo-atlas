# infiniflow/ragflow

⭐ 95,888 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/infiniflow/ragflow) · [官网](https://ragflow.io) · 组织维护 · 中文 README

**面向开发者的 RAG 引擎与 Agent 上下文基础设施平台**

RAGFlow 是一个开源 RAG 引擎，结合 Agent 能力为 LLM 提供上下文层。核心机制包括基于深度文档理解的模板化分块（支持人工干预的可视化分块）、文档与数据集级的知识编译（生成 Wiki、图谱、树、思维导图等产物）、带 Low/Medium/High/Ultra 思考档位的 Agentic 检索、多路召回与融合重排序，以及可追溯引用的溯源展示。兼容 Word/PDF/Excel/网页等异构数据源，通过 API 与业务集成。本地部署支持 Docker 与源码启动（源码需 Go/Clang/CMake 工具链），macOS Docker 平台当前不被支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 24,454 位贡献者
- 涨星:近 1 天 **+58**(自 20261016 起算)

## 能力要点

- 模板化分块与可视化干预，深度文档理解抽取知识
- 知识编译生成 Wiki/Graph/Tree/PageIndex/Mind Maps/Timelines/Skills
- 四档思考模式的多步 Agentic 检索与证据验证
- 提供 MCP 检索工具、Python SDK 与 Agent 技能插件市场

## 适用场景

- 把企业非结构化文档变成可问答的知识库
- 为复杂问题配置多步检索与可溯源引用的 RAG 工作流
- 通过 API 把检索能力集成进业务系统
- 对文档集批量编译生成结构化知识产物

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L57: RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent
> L115: - Streamlined RAG orchestration catered to both personal and large businesses.
> L118: - Intuitive APIs for seamless integration with business.

## 星数曲线

```mermaid
xychart-beta
    title "infiniflow/ragflow 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 94661 --> 95999
    line [94772, 94836, 94866, 94901, 94971, 95051, 95106, 95173, 95197, 95238, 95285, 95382, 95434, 95461, 95484, 95513, 95552, 95584, 95642, 95675, 95700, 95729, 95763, 95796, 95830, 95859, 95888]
```

2026-11-27 94,772 → 2026-12-26 95,888（+1,116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `218e03d31e8d` · [字段定义](../../DATASET.md)*
