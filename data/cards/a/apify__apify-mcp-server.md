# apify/apify-mcp-server

⭐ 20,116 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/apify/apify-mcp-server) · [官网](https://mcp.apify.com) · 组织维护

**给 AI agent 提供 Apify 网页抓取与自动化工具的 MCP 服务器**

Apify 官方 MCP 服务器，把 Apify Store 上数千个 Actor（抓取、爬虫、浏览器自动化工具）以 MCP 工具形式暴露给 AI agent。agent 通过 search-actors 搜索、fetch-actor-details 查看输入/输出模式与定价、call-actor 运行、get-dataset-items 读取结果，无需为每个网站单独装 MCP 服务器。支持托管端点（OAuth/Bearer token）与本地 stdio（npx，Node.js 22+）两种运行方式，工具集默认加载 actors 与 docs 类别，其余按类别或工具名选择加入。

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

- 将数千个 Apify Store Actor 转为 agent 可发现的 MCP 工具
- search→details→call→get-dataset-items 四步调用流程
- 托管端点（OAuth）与本地 stdio（npx @apify/actors-mcp-server）双模式
- 可声明 Actor 输出 schema（JSON Schema，上限 64 KB）供 agent 预知返回结构

## 适用场景

- 让 agent 抓取 Google Maps、社交媒体、电商网站数据
- 为 RAG 抓取网页内容
- SERP 监控与销售线索获取
- 统一入口替代为每个网站单独安装抓取类 MCP 服务器

## 场景标签

`网页抓取` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L19: **The official Apify Model Context Protocol (MCP) server gives AI agents web scraping, data extraction, and browser
> L23: Your agent searches Apify Store, checks an Actor's input and pricing, runs it, and reads the structured results, so
> L21: Apify is the marketplace of ready-to-run tools for AI agents. One connection to the Apify MCP server gives your age

## 星数曲线

```mermaid
xychart-beta
    title "apify/apify-mcp-server 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15556 --> 20530
    line [15970, 16127, 16258, 16381, 16559, 16714, 16890, 17055, 17169, 17289, 17428, 17608, 17892, 18049, 18187, 18303, 18433, 18640, 18893, 19112, 19298, 19413, 19537, 19732, 20116, 20116]
```

2026-11-12 15,970 → 2026-12-11 20,116（+4,146）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c418a84b5ab9` · [字段定义](../../DATASET.md)*
