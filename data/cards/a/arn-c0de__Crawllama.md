# arn-c0de/Crawllama

⭐ 107 · Python · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/arn-c0de/Crawllama) · 个人维护

**本地优先的 AI 研究代理：结合网络搜索与 RAG 回答问题**

本地运行的 Python AI 代理，默认通过 Ollama 进行本地 LLM 推理，可选 OpenAI/Anthropic/Groq 云端后端；将查询经自适应复杂度路由（LOW/MID/HIGH）与 6 节点 LangGraph 多跳推理，结合多提供商网络搜索（ddgs/Brave/Serper）与内嵌 ChromaDB RAG 生成回答。附带 OSINT 套件（邮箱/电话/IP/域名/社交/公司情报）、Tor 匿名模式、带 RBAC/CSRF/审计日志的 FastAPI REST 服务器、健康监控仪表盘与模型 A/B 评测（Model Arena）。提供 CLI 与 REST API 两种使用方式；非商业许可，禁止商用集成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 默认 Ollama 本地推理，可选 OpenAI/Anthropic/Groq 切换
- ChromaDB 混合检索 RAG 与多提供商网络搜索回退
- OSINT 情报套件与 Tor 全局匿名模式（fail-closed 电路验证）
- FastAPI 服务器含 3 层 RBAC、CSRF、Redis 限速与审计日志

## 适用场景

- 在本地用 CLI 或 REST API 让代理结合搜索与 RAG 回答问题
- 对邮箱、IP、域名、公司等信息做 OSINT 情报收集
- 需要 Tor 匿名出口的隐私敏感联网查询
- 通过 Model Arena 对不同模型回答做 A/B 评测

## 场景标签

`Agent 框架` `网页抓取` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Local-first AI research agent combining Adaptive Multi-Hop Reasoning, OSINT intelligence, ChromaDB RAG, Tor mode,
> L20: CrawlLama runs LLM inference locally via **Ollama** by default (with optional **OpenAI**, **Anthropic**, and **Groq

## 星数曲线

```mermaid
xychart-beta
    title "arn-c0de/Crawllama 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22"]
    y-axis "stars" 105 --> 111
    line [110, 109, 110, 108, 107, 106, 107, 107]
```

2026-11-23 110 → 2026-12-22 107（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `b35216e9f749` · [字段定义](../../DATASET.md)*
