# codewith-aditya/Tavilyd

⭐ 71 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/codewith-aditya/Tavilyd) · [官网](https://codewith-aditya.github.io/Tavilyd/) · 个人维护

**自托管的 Tavily 兼容搜索/抽取 API，供 AI agent 使用**

用 Go 编写的自托管搜索、抽取、爬取与研究 API，实现与 Tavily 相同的接口契约（/search、/extract、/map、/crawl、/research 及 Exa 兼容 facade），官方 Tavily SDK 改 base URL 即可接入。检索经自托管 SearXNG，抽取走 HTTP 加无头 Chromium 双层抓取，排序用 GPU 上的 cross-encoder 重排并带 BM25 回退。提供密钥管理、用量计费、PII 拦截与提示注入扫描、MCP server 与 OpenAI 兼容聊天网关。Docker Compose 部署，另有仅 BM25 的最小双容器配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Tavily 兼容接口，官方 SDK 改 base URL 即可用，另含 Exa 兼容 facade
- GPU cross-encoder 重排（bge-reranker-v2-m3）加 BM25 回退，响应头标明排序引擎
- MCP server（stdio/HTTP）与 OpenAI 兼容 /v1/chat/completions 聊天网关
- 密钥管理、每键用量计数、CSV 发票导出、PII 拦截与注入扫描

## 适用场景

- 为 AI agent 提供无需第三方按调用计费的搜索与网页抽取 API
- 用 Claude Desktop、Cursor 等 MCP 客户端调用搜索/抽取/爬取工具
- 给任何 OpenAI 兼容模型服务器注入 search/news/crawl 工具
- 对检索结果需要快照溯源（snapshot_uid）的审计场景

## 场景标签

`语义搜索` `网页抓取` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Self-hosted, Tavily-compatible search, extract, crawl and research for AI agents.
> L37: - **Same wire format.** `POST /search`, `/extract`, `/map`, `/crawl`, `/research` plus an Exa-compatible facade — t
> L78:  MCP server `cmd/mcp`: stdio and `-http :8090`, exposing search/extract/map/crawl/research

## 星数曲线

```mermaid
xychart-beta
    title "codewith-aditya/Tavilyd 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 47
    line [17, 45, 45]
```

2026-12-31 17 → 2027-01-02 45（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3535920dcfd7` · [字段定义](../../DATASET.md)*
