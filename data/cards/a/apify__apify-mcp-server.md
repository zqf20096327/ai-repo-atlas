# apify/apify-mcp-server

⭐ 19,732 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**让 AI agent 通过 MCP 接入 Apify Store 数千抓取与自动化工具的服务器**

Apify 官方 Model Context Protocol 服务器，将 Apify Store 上的数千个 Actor（抓取、爬取、浏览器自动化工具）暴露为 agent 可发现和调用的工具。agent 通过 search-actors 搜索 Actor、fetch-actor-details 读取输入/输出 schema 与定价、call-actor 运行、get-dataset-items 读取结构化结果。支持托管端点（OAuth/Bearer token）与本地 stdio 模式（npx 安装，Node.js 22+）；Actors 在两种模式下均在 Apify 平台运行与存储结果。提供工具按类别/名称选择、文档检索、运行与存储管理等辅助工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将数千个 Apify Store Actor 转为 MCP 工具，agent 可搜索、检查定价、调用并读取结果
- 支持托管（https://mcp.apify.com，OAuth/Bearer）与本地 stdio（npx @apify/actors-mcp-server）两种运行方式
- Server Actor 的输出 schema 以 JSON Schema 在运行前告知 agent（上限 64 KB）
- 附带文档检索、运行/存储读取、任务与调度管理等平台辅助工具

## 适用场景

- 让 agent 抓取社交媒体、搜索引擎、地图、电商等网站数据
- 为 RAG 爬取网页内容作为语料
- 通过一个 MCP 连接完成 SERP 监控、线索生成与 enrichment
- 把特定 Actor（如 instagram-scraper、rag-web-browser）作为独立工具暴露给 agent

## 场景标签

`网页抓取` `浏览器自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so
> L127: The hosted remote MCP server with OAuth is the recommended option. Use the local server when you want to run the M

## 星数曲线

```mermaid
xychart-beta
    title "apify/apify-mcp-server 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14869 --> 19961
    line [15293, 15611, 15755, 15970, 16127, 16258, 16381, 16559, 16714, 16890, 17055, 17169, 17289, 17428, 17608, 17892, 18049, 18187, 18303, 18433, 18640, 18893, 19112, 19298, 19413, 19537, 19537]
```

2026-11-08 15,293 → 2026-12-08 19,537（+4,244）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9098dc599d0a` · [字段定义](../../DATASET.md)*
