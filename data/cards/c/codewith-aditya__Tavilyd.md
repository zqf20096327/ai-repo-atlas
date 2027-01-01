# codewith-aditya/Tavilyd

⭐ 45 · Go · MIT · 推送 2026-12-31 · [GitHub](https://github.com/codewith-aditya/Tavilyd) · [官网](https://codewith-aditya.github.io/Tavilyd/) · 个人维护

**自托管的 Tavily 兼容搜索/提取 API，供 AI agent 使用**

用 Go 实现的自托管搜索与提取服务：通过自建 SearXNG 做检索、自控 Chromium 做两级抓取、GPU 重排序器做相关性排序，接口与 Tavily 线格式一致（/search、/extract、/map、/crawl、/research 及 Exa 兼容门面），官方 Tavily SDK 仅改 base URL 即可接入。附带 MCP 服务器（stdio/HTTP）供 Claude Desktop、Cursor 等客户端调用，提供按 key 计费计数、PII 拦截、注入扫描、Redis/Postgres 共享状态与多副本部署。依赖 SearXNG、Redis、Chromium 等组件。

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

- Tavily 线格式兼容：官方 tavily-python/tavily-js 改 base URL 即可用
- MCP 服务器以工具形式暴露 search/extract/map/crawl/research
- 两级抓取（HTTP→Chromium）、PDF 提取、SSRF 防护与注入扫描
- Redis/Postgres 共享状态，docker compose 多副本与 nginx 边缘负载均衡

## 适用场景

- 为 agent/RAG 管道提供自托管、无按次计费的搜索 API
- 让 Claude Desktop/Cursor 通过 MCP 工具调用自建搜索
- 用 Exa 兼容门面接入已有 Exa 格式的调用方

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Self-hosted, Tavily-compatible search, extract, crawl and research for AI agents.
> L37: - **Same wire format.** `POST /search`, `/extract`, `/map`, `/crawl`, `/research` plus an Exa-compatible facade — t
> L72:  MCP server `cmd/mcp`: stdio and `-http :8090`, exposing search/extract/map/crawl/research

## 星数曲线

```mermaid
xychart-beta
    title "codewith-aditya/Tavilyd 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 47
    line [17, 45]
```

2026-12-31 17 → 2027-01-01 45（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b9fb2cdae6da` · [字段定义](../../DATASET.md)*
