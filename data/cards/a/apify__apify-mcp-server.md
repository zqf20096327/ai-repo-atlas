# apify/apify-mcp-server

⭐ 19,537 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**把 AI agent 接入 Apify Store 数千个抓取工具的 MCP 服务器**

Apify 官方的 Model Context Protocol 服务器，向 AI agent 暴露 Apify Store 中的数千个 Actor（网页抓取、数据提取、浏览器自动化）。Agent 通过 search-actors/fetch-actor-details/call-actor/get-dataset-items 四步发现并调用 Actor，服务器还提供文档检索、运行与存储管理、任务调度、API 调用等辅助工具。支持托管端点（OAuth/Bearer token，mcp.apify.com）与本地 stdio 模式（npx @apify/actors-mcp-server，需 Node.js 22+）；另提供 MCP bundle 文件与 Docker MCP 目录条目。Actor 的执行与数据存储仍在 Apify 平台。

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

- 通过 search-actors/call-actor/get-dataset-items 等工具让 agent 发现并调用 Apify Store 的 Actor
- 支持托管 HTTP（OAuth/Bearer）与本地 stdio（npx @apify/actors-mcp-server）两种运行方式
- 依据 Actor 声明的输入/输出 schema 自动生成工具参数与输出 schema
- 附带文档检索、运行日志、任务调度、Apify API 等辅助工具

## 适用场景

- 让 agent 抓取电商、社交媒体、地图等网站数据
- 为 RAG 抓取网页内容
- 为营销场景做 SERP 监控与线索获取

## 场景标签

`网页抓取` `浏览器自动化` `RAG` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `412af8b78254` · [字段定义](../../DATASET.md)*
