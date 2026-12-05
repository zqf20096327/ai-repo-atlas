# arn-c0de/Crawllama

⭐ 108 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/arn-c0de/Crawllama) · 个人维护

**本地运行的 AI 研究代理：结合 Ollama 推理、网络搜索与 RAG 回答问题**

CrawlLama 是一个本地优先的 AI 研究代理：默认通过 Ollama 在本地运行 LLM 推理（可选 OpenAI/Anthropic/Groq 云端后端），配合 ddgs/Brave/Serper 多源网络搜索与内嵌 ChromaDB RAG，查询经自适应复杂度路由（LOW/MID/HIGH）与 LangGraph 多跳推理后给出答案。附带 OSINT 套件（邮箱/电话/IP/域名/社交平台）、Tor 匿名模式、SSRF 加固抓取器、FastAPI REST 服务器（API key、RBAC、CSRF、审计日志）及健康监控与模型评测面板。以 Python/uv 从源码安装，面向需要本地化研究与 OSINT 查询的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Ollama 推理 + 可选 OpenAI/Anthropic/Groq 云后端切换
- 多源网络搜索（ddgs/Brave/Serper）与内嵌 ChromaDB 混合检索 RAG
- OSINT 套件覆盖邮箱、电话、IP、域名、12 平台社交情报
- Tor 模式（fail-closed 电路校验）与 FastAPI 服务器的 RBAC/CSRF/审计日志

## 适用场景

- 离线环境下让本地模型结合网络检索回答多跳问题
- 对邮箱、电话、IP、域名等做 OSINT 情报查询
- 通过 REST API 将研究代理集成到自有工作流
- 在隐私敏感场景下经 Tor 匿名执行外发查询

## 场景标签

`网页抓取` `RAG` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Local-first AI research agent combining Adaptive Multi-Hop Reasoning, OSINT intelligence, ChromaDB RAG, Tor mode,
> L20: CrawlLama runs LLM inference locally via **Ollama** by default (with optional **OpenAI**, **Anthropic**, and **Groq

## 星数曲线

```mermaid
xychart-beta
    title "arn-c0de/Crawllama 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05"]
    y-axis "stars" 105 --> 111
    line [109, 106, 109, 110, 109, 110, 108, 108]
```

2026-11-02 109 → 2026-12-05 108（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `1dd234c4e70f` · [字段定义](../../DATASET.md)*
