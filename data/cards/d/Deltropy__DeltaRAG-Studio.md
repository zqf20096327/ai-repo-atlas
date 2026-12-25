# Deltropy/DeltaRAG-Studio

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/Deltropy/DeltaRAG-Studio) · [官网](https://studio.deltropy.com) · 个人维护 · 中文 README

**面向频繁修订文档的知识引擎：确定性增量摄取与双时态检索**

DeltaRAG 是一个面向持续修订语料的知识引擎与研究平台，附 React 19 Studio 工作台。核心机制是把内容身份（BLAKE3 哈希复用向量）、引用位置（跨版本锚点重建）与生效时间（三分区双时态）分开管理，摄取阶段不使用生成式模型，理解推迟到查询时。支持页级跳过与块复用的增量更新、point-in-time 与跨版本 diff 检索、工作区隔离与 RBAC、OKF v0.3 导入导出及 MCP 接入。README 自述为研究平台与参考实现，非通用企业产品，并报告了增量维护在部分场景比全量重建更慢等负结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性增量摄取：页跳过 + BLAKE3 块复用，摄取阶段不用生成式模型
- 三分区双时态隔离，支持 latest / point_in_time / timeline_diff 检索
- 零 OCR 视觉嵌入处理图表与表格（visual_region + CAS）
- 内置 BEIR 协议评测，可与 LlamaIndex / Haystack 基线对比

## 适用场景

- 维护技术标准、法规、合同等频繁修订的文档知识库
- 需要追溯条款历史版本与时效的合规审计检索
- 构建带引用定位的多租户文档问答系统
- 在公开数据集上复现与对比 RAG 检索基线

## 场景标签

`RAG` `语义搜索` `多模态` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L19: **DeltaRAG** is a maintenance-first knowledge engine for documents that keep changing. Most retrieval stacks spend 
> L27: Ingestion needs no generative model. Query-time reranking is optional, and an external model can drive retrieval ov
> L29: **Scope.** This is a research platform and reference implementation, not a general-purpose enterprise product. It i

## 星数曲线

```mermaid
xychart-beta
    title "Deltropy/DeltaRAG-Studio 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-25"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-19 4 → 2026-12-25 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9aaf987202b9` · [字段定义](../../DATASET.md)*
