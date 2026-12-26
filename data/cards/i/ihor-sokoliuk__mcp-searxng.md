# ihor-sokoliuk/mcp-searxng

⭐ 1,440 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ihor-sokoliuk/mcp-searxng) · [官网](https://www.npmjs.com/package/mcp-searxng) · 个人维护

**为 AI 助手接入自托管 SearXNG 网页搜索的 MCP 服务器**

一个 MCP 服务器，集成 SearXNG API，使 Claude、Cursor 等 MCP 客户端具备网页搜索能力。提供 searxng_web_search、web_url_read、reverse_image_search 等工具，支持分页、过滤、网页/PDF 内容读取、实例能力探测与查询建议。需自备开启 JSON 输出的 SearXNG 实例；支持 STDIO 与 HTTP 传输、npm/Docker 分发、静态 bearer 与可选 OAuth 鉴权。隐私取决于所连接实例的部署方式。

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

- 提供网页搜索、URL 读取（Markdown/JSON）、以图搜图等 5 个 MCP 工具
- 支持 STDIO 与 Streamable HTTP 两种传输，含静态 bearer 与可选 OAuth 保护
- 可选副本故障转移/扇出、HTML 回退、缓存、代理与浏览器求解器集成
- 通过 npm 与 Docker 官方分发，支持本地构建与 Compose

## 适用场景

- 让 Claude Desktop、Cursor 等 MCP 客户端搜索网页并读取来源
- 在不依赖付费搜索 API key 的前提下为 AI 助手提供搜索
- 自托管 SearXNG 实例以控制搜索查询的流转

## 场景标签

 · 领域:AI 工具集成/搜索

## 证据(README 行号)

> L15: An MCP server that integrates the SearXNG API, giving AI assistants web search capabilities.
> L97: `MCP client → mcp-searxng → SearXNG → search engines`
> L145: The project-maintained distribution methods are **npm** (including **npx**)

## 星数曲线

```mermaid
xychart-beta
    title "ihor-sokoliuk/mcp-searxng 星数(近 25 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1383 --> 1445
    line [1388, 1395, 1394, 1395, 1396, 1400, 1401, 1404, 1405, 1406, 1408, 1410, 1416, 1417, 1418, 1419, 1420, 1421, 1425, 1428, 1429, 1433, 1437, 1439, 1440]
```

2026-11-27 1,388 → 2026-12-26 1,440（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `147cd43b9f27` · [字段定义](../../DATASET.md)*
