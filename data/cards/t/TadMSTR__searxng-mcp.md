# TadMSTR/searxng-mcp

⭐ 33 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/TadMSTR/searxng-mcp) · [官网](https://www.npmjs.com/package/@tadmstr/searxng-mcp) · 个人维护

**给 AI agent 提供隐私网页搜索的 MCP 服务器**

基于自托管 SearXNG 实例的 MCP 服务器，为 Claude Code、LibreChat 等 agent 提供无需第三方搜索 API 的网页搜索工具。仅 SearXNG 为必需项，其余能力分层叠加：本地 ML 交叉编码器重排结果、Firecrawl/Crawl4AI/进程内原始抓取构成的多级抓取级联获取全文、Ollama 提供查询扩展与带引用的摘要；另有按域名学习各抓取层成功率的域名能力数据库、持久缓存、站点爬取工具与 OpenTelemetry/NATS 可观测性。通过 npx 或 Docker/GHCR 镜像部署，提供四档 compose 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅要求 SearXNG，其余组件可选且逐层降级
- 四级抓取级联（Firecrawl/Crawl4AI/raw/Wayback）与按域名学习的路由数据库
- 本地 CPU-only 重排模型，无 API key、模型内置无冷启动
- 提供 search/fetch_url/search_and_summarize/crawl_site 等 7 个 MCP 工具与 2 个只读 Resource

## 适用场景

- 为 Claude Code 或 LibreChat agent 接入不外发查询的搜索能力
- 在本地/内网环境部署自托管的网页搜索与全文抓取管线
- 对 JS 渲染页面、反爬挑战页做分级行回退抓取

## 场景标签

`网页抓取` `语义搜索` · 领域:效率与自动化

## 证据(README 行号)

> L8: An MCP server for private web search via a self-hosted SearXNG instance. SearXNG is the only requirement; everything
> L10: Designed for use with Claude Code and LibreChat agents that need web search without sending queries to a third-part
> L154: |`search`|Search via SearXNG with local ML reranking, plus SearXNG's own direct answers, infoboxes and suggestions

## 星数曲线

```mermaid
xychart-beta
    title "TadMSTR/searxng-mcp 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-20", "2026-12-03", "2026-12-05", "2026-12-08"]
    y-axis "stars" 24 --> 34
    line [25, 26, 27, 28, 29, 30, 32, 33, 33]
```

2026-11-08 25 → 2026-12-08 33（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `81b8b7dc1a8c` · [字段定义](../../DATASET.md)*
