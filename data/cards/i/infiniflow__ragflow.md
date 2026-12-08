# infiniflow/ragflow

⭐ 95,238 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/infiniflow/ragflow) · [官网](https://ragflow.io) · 组织维护 · 中文 README

**开源 RAG 引擎：把复杂数据转成生产可用的检索增强与 Agent 系统**

RAGFlow 是一个检索增强生成（RAG）引擎，定位为面向 LLM 的上下文层。核心机制包括基于模板的可解释分块与可视化人工干预、文档级与数据集级的 Knowledge Compilation（生成 Wiki、图、树、PageIndex 等结构化知识产物）、多步 Agentic Retrieval（Low–Ultra 四档思考深度），以及带可溯源引用的接地回答。支持 Word、PDF、扫描件、网页等异构数据源接入，提供 API 与 Web UI。部署方式为 Docker Compose（推荐 4 核 16GB 起）或从源码构建（需 Go/Clang/CMake），macOS 平台暂不支持。用户需自行在模型页配置 LLM、embedding 与 reranker。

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

- 模板化分块与可视化干预，支持无限 token 规模的检索
- Knowledge Compilation 生成 Wiki/Graph/Tree/Skills 等知识产物
- Agentic Retrieval 提供四档思考深度控制检索推理深度
- 提供 MCP 检索工具与 Python SDK 的 agent 插件

## 适用场景

- 给企业知识库搭一套带引用溯源的问答系统
- 把 Word/PDF/扫描件/网页等异构文档解析成可检索知识
- 用现成 agent 模板编排生产级 RAG 工作流

## 场景标签

`RAG` `文档解析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L57: RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent
> L126: Local deployment supports both Docker deployment and launching from source. Docker is suitable for quick evaluatio
> L208: 6. After signing in, add an LLM, embedding, and reranker on the model provider page, including the model name, ser

## 星数曲线

```mermaid
xychart-beta
    title "infiniflow/ragflow 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 93634 --> 95383
    line [93779, 93967, 94041, 94093, 94126, 94154, 94194, 94255, 94324, 94391, 94443, 94485, 94509, 94541, 94603, 94708, 94772, 94836, 94866, 94901, 94971, 95051, 95106, 95173, 95197, 95238, 95238]
```

2026-11-08 93,779 → 2026-12-08 95,238（+1,459）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `07d82e3e3644` · [字段定义](../../DATASET.md)*
