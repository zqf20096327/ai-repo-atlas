# ihor-sokoliuk/mcp-searxng

⭐ 1,410 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/ihor-sokoliuk/mcp-searxng) · [官网](https://www.npmjs.com/package/mcp-searxng) · 个人维护

**让 Claude/Cursor 等 MCP 客户端通过自托管 SearXNG 做隐私网页搜索**

一个 MCP 服务器，将 SearXNG API 接入 AI 客户端，使其获得网页搜索与网页阅读能力。提供工具包括网页搜索（分页、过滤、结构化输出）、图片搜索、URL 读取（HTML/文本/PDF）、查询建议、实例能力发现与反向图搜索。需要用户自行运行或信任一个启用 JSON 输出的 SearXNG 实例；支持 STDIO 与 HTTP 传输，通过 npm、npx、Docker 或 Docker Compose 分发，无需商业搜索 API key。隐私程度取决于所用 SearXNG 实例的部署方式。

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

- 提供 searxng_web_search、web_url_read、reverse_image_search 等 5 个 MCP 工具
- 支持 STDIO 与 Streamable HTTP 传输，含 bearer 与可选 OAuth 保护
- 支持副本实例故障转移/扇出、HTML 回退、缓存、代理与浏览器求解器
- 通过 npm/npx 与 Docker（含 Compose）分发，无需付费搜索 API key

## 适用场景

- 让 Claude Desktop、Cursor 等 MCP 客户端获得网页搜索能力
- 自托管搜索后端以避免查询流向第三方搜索运营商
- 读取指定 URL 的 HTML/文本/PDF 内容供 AI 引用
- 按图片 URL 执行反向图搜索

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: An MCP server that integrates the SearXNG API, giving AI assistants web search capabilities.
> L21: You need an existing **SearXNG instance with JSON search enabled**. This project

## 星数曲线

```mermaid
xychart-beta
    title "ihor-sokoliuk/mcp-searxng 星数(近 25 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1353 --> 1415
    line [1359, 1358, 1366, 1369, 1372, 1375, 1376, 1379, 1380, 1378, 1381, 1385, 1388, 1395, 1394, 1395, 1396, 1400, 1401, 1404, 1405, 1406, 1408, 1410, 1410]
```

2026-11-12 1,359 → 2026-12-11 1,410（+51）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `3060c8260bf6` · [字段定义](../../DATASET.md)*
