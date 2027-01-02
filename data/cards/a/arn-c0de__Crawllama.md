# arn-c0de/Crawllama

⭐ 109 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/arn-c0de/Crawllama) · 个人维护

**本地优先 AI 研究代理：本地 LLM + 网络搜索与 RAG 回答问题**

基于 Python 的本地 AI agent，默认通过 Ollama 在本地运行 LLM 推理，结合多源网络搜索（ddgs/Brave/Serper）与内置 ChromaDB RAG 检索，经由自适应复杂度路由与 LangGraph 多跳推理生成回答。提供交互式 CLI 与带 RBAC/CSRF 的 FastAPI REST 服务，附带 OSINT 套件（邮箱/电话/IP/域名/社交）、Tor 匿名模式、插件系统与健康监控。要求 Git、Ollama 与 Python 3.11.5+，通过 uv 同步环境运行。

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

- 默认 Ollama 本地推理，可选切换 OpenAI/Anthropic/Groq 云后端
- ChromaDB 混合检索 RAG 与 6 节点 LangGraph 多跳推理
- OSINT 套件与 Tor 全局匿名模式（fail-closed 电路验证）
- FastAPI 服务带 RBAC、CSRF、审计日志与 Redis 限流

## 适用场景

- 本地化环境下让 AI 代理联网检索并回答问题
- 对公开信息做合规的 OSINT 调查（邮箱/域名/IP 等）
- 通过 REST API 将问答代理集成到自有系统
- 在隐私敏感场景用 Tor 模式路由所有出站流量

## 场景标签

`RAG` `网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Local-first AI research agent combining Adaptive Multi-Hop Reasoning, OSINT intelligence, ChromaDB RAG, Tor mode,
> L20: CrawlLama runs LLM inference locally via **Ollama** by default (with optional **OpenAI**, **Anthropic**, and **Groq
> L59: |**Adaptive & Multi-Hop Agents**|Automatic `LOW / MID / HIGH` complexity routing, explicit search-intent floor (EN+

## 星数曲线

```mermaid
xychart-beta
    title "arn-c0de/Crawllama 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105 --> 111
    line [110, 108, 107, 106, 107, 108, 109, 109]
```

2026-12-03 110 → 2027-01-02 109（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f932952c5c9a` · [字段定义](../../DATASET.md)*
