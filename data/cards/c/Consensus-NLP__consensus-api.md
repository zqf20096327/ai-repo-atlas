# Consensus-NLP/consensus-api

⭐ 18 · MIT · 推送 2026-12-15 · [GitHub](https://github.com/Consensus-NLP/consensus-api) · [官网](https://docs.consensus.app/api-get-started) · 组织维护

**为 RAG/AI 代理提供 4 亿+学术论文语义搜索的 REST API**

Consensus 提供的 REST API，对 4 亿+学术文章（含全部 PubMed）做语义搜索，单次调用返回相关性排序的论文及 DOI、引用数、研究类型、样本量、期刊分区与要点摘要；另提供 Threads 端点由研究代理返回带引用的书面答案。面向构建 RAG、AI 代理与文献综述工具的开发者。通过 API key 鉴权，免费账户可用，付费计划解锁全文摘录与更高配额；/v1beta 引用端点为 beta，/v1/quick_search 将于 2027-02-07 移除。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次调用返回相关性排序论文与 DOI、引用数、研究类型、样本量、SJR 分区等证据信号
- Threads API 由研究代理执行多步检索并返回带引用的书面答案
- 支持 19 种研究设计、期刊质量、医学模式等多维过滤器
- 提供 MCP 服务器供 Claude、ChatGPT、Cursor 等 MCP 客户端远程接入

## 适用场景

- 为 RAG 流水线检索可引用的同行评审论文与全文片段
- 给 AI 代理配备文献搜索工具或委托整个研究任务
- 构建文献综述与系统性综述的筛选与监测工具
- 核查草稿中的论断是否被所引论文支持

## 场景标签

`RAG` `语义搜索` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L10: The Consensus API is a REST API for semantic search over **400M+ scholarly articles, including 350M peer-reviewed p
> L12: Use it to ground LLM answers, RAG pipelines and AI agents in real, citable research, or to build literature review,
> L115: - **RAG and LLM grounding.** Retrieve peer-reviewed papers and full-text passages to ground a chatbot or assistant

## 星数曲线

```mermaid
xychart-beta
    title "Consensus-NLP/consensus-api 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `43b11e813b9c` · [字段定义](../../DATASET.md)*
