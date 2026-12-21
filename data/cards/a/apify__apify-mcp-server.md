# apify/apify-mcp-server

⭐ 21,726 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**让 AI agent 通过 Apify Store 的数千爬虫工具抓取网页数据**

Apify 官方的 Model Context Protocol 服务器，托管端点为 https://mcp.apify.com，也可通过 npm 包 @apify/actors-mcp-server 在本地以 stdio 运行。它把 Apify Store 中的 Actors（服务器端爬虫与自动化程序）暴露为 agent 可发现和调用的工具：搜索 Actor、查看输入模式与定价、执行运行、从数据集读取结构化结果。支持 OAuth 或 Bearer token 认证，可按类别或工具名选择加载内容，Actors 在两种模式下均在 Apify 平台上运行。使用需 Node.js 22+（本地模式）及 Apify 账号。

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

- 将 Apify Store 数千个 Actors 作为 MCP 工具供 agent 调用
- 提供 search-actors/fetch-actor-details/call-actor/get-dataset-items 四步工作流
- 支持托管远程服务器（OAuth）与本地 stdio 两种运行模式
- 可按输入 schema 将单个 Actor 暴露为独立工具

## 适用场景

- 让 agent 从社交媒体和电商网站抓取数据
- 为 RAG 抓取网站内容
- SERP 监控与线索生成/富化
- 用一个 MCP 服务器替代为每个站点单独装爬虫工具

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so
> L138: Actors are serverless programs on the Apify platform. Each one does a specific job, like scraping Google Maps, cra

## 星数曲线

```mermaid
xychart-beta
    title "apify/apify-mcp-server 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 16846 --> 22169
    line [17289, 17428, 17608, 17892, 18049, 18187, 18303, 18433, 18640, 18893, 19112, 19298, 19413, 19537, 19732, 20116, 20297, 20430, 20540, 20677, 20910, 21050, 21299, 21464, 21584, 21726]
```

2026-11-22 17,289 → 2026-12-21 21,726（+4,437）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c6d30894c57d` · [字段定义](../../DATASET.md)*
