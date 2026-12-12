# apify/apify-mcp-server

⭐ 20,430 · TypeScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**让 AI agent 接入 Apify 数千抓取/自动化工具的 MCP 服务器**

Apify 官方的 Model Context Protocol 服务器，托管端点为 https://mcp.apify.com，也可通过 npx 本地以 stdio 运行。agent 通过 search-actors、fetch-actor-details、call-actor、get-dataset-items 四步搜索 Apify Store、查看输入模式与定价、运行 Actor 并读取结构化结果；工具按类别或名称选择加载，支持暴露单个 Actor 为独立工具，以及调用自带 MCP 服务器的 Actor。托管模式用 OAuth 或 Bearer token 认证，本地模式用 APIFY_TOKEN 环境变量或 Apify CLI 登录。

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

- 四步工具链：搜索 Actor→查看详情→调用→读取数据集结果
- 托管（Streamable HTTP + OAuth）与本地 stdio 两种运行模式
- 单个 Actor 可按其输入 schema 自动生成为独立工具
- 附带 Apify 平台文档搜索、运行/存储管理等 helper 工具

## 适用场景

- 让 agent 从社交媒体、搜索引擎、电商等网站抓取数据
- 为 RAG 抓取网页内容
- agent 自主在 Apify Store 发现并选用合适的工具

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so
> L138: Actors are serverless programs on the Apify platform. Each one does a specific job, like scraping Google Maps, cra

## 星数曲线

```mermaid
xychart-beta
    title "apify/apify-mcp-server 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 15710 --> 20714
    line [16127, 16258, 16381, 16559, 16714, 16890, 17055, 17169, 17289, 17428, 17608, 17892, 18049, 18187, 18303, 18433, 18640, 18893, 19112, 19298, 19413, 19537, 19732, 20116, 20297]
```

2026-11-13 16,127 → 2026-12-12 20,297（+4,170）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7863cb7833fb` · [字段定义](../../DATASET.md)*
