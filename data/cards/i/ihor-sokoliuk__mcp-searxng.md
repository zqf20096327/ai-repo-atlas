# ihor-sokoliuk/mcp-searxng

⭐ 1,425 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/ihor-sokoliuk/mcp-searxng) · [官网](https://www.npmjs.com/package/mcp-searxng) · 个人维护

**给 AI 助手提供 SearXNG 隐私网页搜索的 MCP 服务器**

一个 MCP 服务器，将 SearXNG API 接入 AI 助手，为其提供网页搜索能力。支持 STDIO 与 Streamable HTTP 两种传输方式，提供网页搜索（分页/过滤）、图片查找、URL 阅读（Markdown/JSON）、反向图搜索、查询建议等工具；支持副本容错、缓存、代理、OAuth/bearer 认证。要求用户自备开启 JSON 输出的 SearXNG 实例；通过 npm 或 Docker 分发，需 Node.js 22+（Docker 镜像自带运行时）。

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

- 提供 searxng_web_search、web_url_read、reverse_image_search 等 MCP 工具
- 支持 STDIO 与 Streamable HTTP 传输，含 bearer 与可选 OAuth 认证
- 支持多副本容错/扇出、HTML fallback、缓存与代理
- 经 npm 与 Docker（含 Compose）分发，镜像可用 Cosign 验签

## 适用场景

- 让 Claude Desktop、Cursor 等 MCP 客户端具备网页搜索能力
- 自托管 SearXNG 实例时为 AI 助手提供可控的搜索通道
- 读取指定 URL 内容并转为 Markdown 供模型使用

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L15: An MCP server that integrates the SearXNG API, giving AI assistants web search capabilities.
> L21: You need an existing **SearXNG instance with JSON search enabled**. This project
> L97: `MCP client → mcp-searxng → SearXNG → search engines`

## 星数曲线

```mermaid
xychart-beta
    title "ihor-sokoliuk/mcp-searxng 星数(近 25 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 1372 --> 1425
    line [1376, 1379, 1380, 1378, 1381, 1385, 1388, 1395, 1394, 1395, 1396, 1400, 1401, 1404, 1405, 1406, 1408, 1410, 1416, 1417, 1418, 1419, 1420, 1421, 1421]
```

2026-11-20 1,376 → 2026-12-19 1,421（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `136dcf6123fc` · [字段定义](../../DATASET.md)*
