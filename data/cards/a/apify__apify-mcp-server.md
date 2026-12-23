# apify/apify-mcp-server

⭐ 22,060 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**让 AI agent 通过 MCP 接入 Apify 平台数千个抓取工具的服务器**

Apify 官方的 Model Context Protocol 服务器，向 AI agent 开放 Apify Store 中的数千个 Actor（网页抓取、爬虫、浏览器自动化工具）。agent 通过 search-actors、fetch-actor-details、call-actor、get-dataset-items 等工具搜索、检查定价、运行 Actor 并读取结构化结果。支持托管端点 mcp.apify.com（OAuth/Bearer token）与本地 stdio 运行（npx 包，需 Node.js 22+）。MIT 许可，附带 Apify CLI 一键配置多个 MCP 客户端。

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

- 通过 MCP 协议将 Apify Store 的数千个 Actor 暴露为 agent 可调用的工具
- Actor 输出 schema 声明机制，运行前告知 agent 返回结构
- 提供文档检索、运行/存储管理、任务调度等 helper 工具
- 托管 HTTP 与本地 stdio 双模式运行

## 适用场景

- 让 agent 抓取社交媒体、搜索引擎、地图与电商数据
- 为 RAG 流程爬取网站内容
- 通过一个 MCP 服务器替代为每个站点单独安装服务器

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L21: Apify is the marketplace of ready-to-run tools for AI agents. One connection to the Apify MCP server gives your age
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so

## 星数曲线

```mermaid
xychart-beta
    title "apify/apify-mcp-server 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 16965 --> 22523
    line [17428, 17608, 17892, 18049, 18187, 18303, 18433, 18640, 18893, 19112, 19298, 19413, 19537, 19732, 20116, 20297, 20430, 20540, 20677, 20910, 21050, 21299, 21464, 21584, 21726, 21894, 22060]
```

2026-11-24 17,428 → 2026-12-23 22,060（+4,632）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c08c4ee27c2d` · [字段定义](../../DATASET.md)*
