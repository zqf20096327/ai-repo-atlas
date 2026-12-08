# infiniflow/ragflow

⭐ 95,285 · Go · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/infiniflow/ragflow) · [官网](https://ragflow.io) · 组织维护

**为开发者与企业提供 RAG 引擎与上下文基础设施**

开源 RAG 引擎，定位为面向 agent 的上下文基础设施。核心机制包括基于模板的文档分块（支持 Word、PDF、扫描件、网页等异构数据源）、知识编译（生成 Wiki、图谱、思维导图等结构化产物）、多步 agentic 检索（Low 至 Ultra 四档思考模式）与带引用溯源的答案生成。提供 Docker 与源码两种本地部署方式，含 Web UI 与 API；模型侧需自行配置 LLM、embedding 与 reranker 服务地址及 API key。当前 Docker 部署不支持 macOS。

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

- 基于深度文档理解的模板化分块，支持多种复杂格式
- 知识编译：文档/数据集级生成 Wiki、Graphs、PageIndex 等产物
- Agentic 多步检索，提供 Low/Medium/High/Ultra 四档思考模式
- 可视化分块干预与可溯源引用

## 适用场景

- 把企业非结构化文档构建为可检索的知识库
- 为复杂问题做多步检索与证据核验的问答系统
- 通过 API 将 RAG 能力集成到业务系统

## 场景标签

`RAG` `文档解析` · 领域:知识与检索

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `b3911149a339` · [字段定义](../../DATASET.md)*
