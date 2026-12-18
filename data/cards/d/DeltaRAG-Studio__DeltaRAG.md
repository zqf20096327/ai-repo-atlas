# DeltaRAG-Studio/DeltaRAG

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/DeltaRAG-Studio/DeltaRAG) · [官网](https://app.deltarag.org) · 组织维护 · 中文 README

**面向频繁修订文档的确定性增量检索知识引擎**

DeltaRAG 是面向持续修订语料的知识引擎与研究平台：摄取阶段不使用生成式模型，通过 BLAKE3 内容哈希实现未变更文本的向量复用与页面跳过，并将内容身份、引用位置与生效时间三者分离，提供三分区双时态隔离、时间点检索与跨版本对比。附带 React Studio 工作台（AI 对话、结构探索、版本对比、检索调参）与 MCP 接入、HTTP 工具 API、多租户 RBAC。定位为参考实现而非通用企业产品，基准报告含负面结果与边界说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 摄取阶段确定性增量处理，无需生成式模型，未变更文本复用向量
- 内容/引用/生效时间三分离，三分区双时态检索（latest/point_in_time/timeline_diff）
- 内置 BEIR 协议评测，可对比 LlamaIndex、Haystack 及公开基线
- 多供应商模型池：DashScope、Jina AI、本地 vLLM、Ollama、OpenAI 兼容 API

## 适用场景

- 技术标准、法规、合同等频繁修订文档的检索与版本追踪
- 审计场景下按时间点回溯历史版本的条款内容
- 自建知识库时按知识库绑定不同的嵌入/重排/对话模型
- 零 OCR 处理含图表与表格的 PDF 文档检索

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L19: **DeltaRAG** is a maintenance-first knowledge engine for documents that keep changing. Most retrieval stacks spend 
> L27: Ingestion needs no generative model. Query-time reranking is optional, and an external model can drive retrieval ov
> L105: - **Knowledge-base interoperability**: export a knowledge base as an OKF v0.3 bundle (Markdown + YAML frontmatter,

## 星数曲线

```mermaid
xychart-beta
    title "DeltaRAG-Studio/DeltaRAG 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-14 4 → 2026-12-18 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a7d69f638f02` · [字段定义](../../DATASET.md)*
