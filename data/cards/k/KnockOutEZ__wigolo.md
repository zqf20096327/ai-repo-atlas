# KnockOutEZ/wigolo

⭐ 5,619 · TypeScript · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/KnockOutEZ/wigolo) · [官网](https://wigolo.app) · 个人维护

**给 AI 编码 agent 提供本地优先的网页搜索抓取 MCP 服务**

wigolo 是一个面向 AI agent 的本地优先网页工具层，以 MCP 服务器、REST API、CLI 及 TypeScript/Python SDK 形式提供 search/fetch/crawl/extract/cache/find_similar/research/agent/diff/watch 等工具。核心工具无需 API key、缓存与模型数据留在 ~/.wigolo/ 本地目录；research/agent 等综合类工具可选接入 Gemini/Anthropic/OpenAI/Groq 或本地 Ollama。通过 npx wigolo init 安装本地引擎（浏览器引擎与端侧模型），支持一条命令为 Claude Code/Cursor 等 agent 写入 MCP 配置。要求 Node ≥ 22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP/REST/SDK/CLI 四种接口提供 10 个网页工具
- 核心搜索抓取工具无 API key、$0/query，数据留在本地
- 一条命令为 Claude Code/Cursor 等 9 个 agent 写入 MCP 配置
- search 支持 18 个引擎适配器、rank fusion 与逐结果可解释评分

## 适用场景

- 让编码 agent 在对话中直接查询实时网页并引用来源
- 自托管 agent 通过 REST API 接入搜索抓取能力
- 监控网页变化并通过 webhook 推送 diff
- 本地离线复用已抓取页面做语义检索

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L34: wigolo gives an AI agent one surface for everything web-related: **search, fetch, crawl, extract, cache, find-simil
> L7:  and beyond&nbsp;&nbsp;**LangChain · CrewAI · LlamaIndex · Vercel AI SDK · n8n & self-hosted agents · any MCP client

## 星数曲线

```mermaid
xychart-beta
    title "KnockOutEZ/wigolo 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 5538 --> 5615
    line [5544, 5548, 5554, 5557, 5560, 5559, 5558, 5560, 5561, 5566, 5567, 5568, 5567, 5566, 5568, 5572, 5576, 5574, 5576, 5578, 5580, 5581, 5582, 5594, 5609]
```

2026-11-15 5,544 → 2026-12-14 5,609（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `383da1782101` · [字段定义](../../DATASET.md)*
