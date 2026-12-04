# infiniflow/ragflow

⭐ 95,106 · Go · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/infiniflow/ragflow) · [官网](https://ragflow.io) · 组织维护 · 中文 README

**面向企业的 RAG 引擎：文档理解、检索增强与 Agent 编排**

RAGFlow 定位为 agent 原生数据库与检索增强生成（RAG）引擎，为 LLM 提供上下文层。核心机制包括基于模板的文档分块（可视化可人工干预）、Knowledge Compilation（将文档/数据集编译为 Wiki、图谱、树、思维导图等结构化产物）、四档思考深度的 Agentic Retrieval 多步检索，以及带可溯源引用的回答。支持 Word/PPT/Excel/PDF/扫描件/网页等异构数据源，可配置 LLM、嵌入与重排模型，提供 API 集成。部署支持 Docker 与源码构建，另提供云服务。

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

- 模板化分块与分块可视化，支持人工干预与溯源引用
- Knowledge Compilation 生成 Wiki/Graph/Tree/PageIndex/Mind Map/Timeline/Skills
- Agentic Retrieval 提供 Low/Medium/High/Ultra 四档检索推理深度
- 兼容多格式异构数据源，多路召回配融合重排

## 适用场景

- 把企业内部文档构建成可问答、带引用的知识库
- 对复杂问题做多步检索并核验证据后生成回答
- 通过 API 将 RAG 能力集成到自有业务系统
- 将文档与数据集编译成结构化知识产物复用

## 场景标签

`RAG` `文档解析` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L57: RAGFlow is a leading open-source Retrieval-Augmented Generation (RAG) engine that fuses cutting-edge RAG with Agent
> L100: - Perform multi-step retrieval for complex questions: the model analyzes the question and, when needed, breaks it 
> L126: Local deployment supports both Docker deployment and launching from source. Docker is suitable for quick evaluatio

## 星数曲线

```mermaid
xychart-beta
    title "infiniflow/ragflow 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 92578 --> 95335
    line [93258, 93297, 92807, 93779, 93967, 94041, 94093, 94126, 94154, 94194, 94255, 94324, 94391, 94443, 94485, 94509, 94541, 94603, 94708, 94772, 94836, 94866, 94901, 94971, 95051, 95106]
```

2026-11-01 93,258 → 2026-12-04 95,106（+1,848）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `d0d0e0490a91` · [字段定义](../../DATASET.md)*
