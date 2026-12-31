# jorekai/db-timetable-mcp

⭐ 19 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/jorekai/db-timetable-mcp) · [官网](https://db-timetable-mcp-web.vercel.app/de) · 个人维护

**把德国铁路 OpenBoards 时刻表数据接入 MCP 客户端的服务器**

基于官方 TypeScript SDK 实现的 Model Context Protocol 服务器，将德铁 OpenBoards API 的到发信息转为带语义结构的 JSON，按车站合并到达与出发，并内置德国车站索引供名称/EVA/DS100 搜索。提供 getDepartures、getArrivals、getStationBoard、findStations 四个工具，支持 stdio 与 Streamable HTTP 两种传输，含 Docker Compose 部署方式。运行需 Node.js 22/24/26 LTS 及 DB API Marketplace 的 Open Boards 订阅凭证；v3 用 OpenBoards 取代了旧 Timetables API，部分旧工具已移除。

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

- 四个 MCP 工具：到发查询、合并车站板、车站搜索
- 输出 structuredContent 与描述性 JSON schema，数据模型可经 MCP resource 读取
- 支持 stdio 与 Streamable HTTP 传输，提供 Docker Compose 部署
- 内置源自 NeTEx 导出的德国车站索引

## 适用场景

- 在 Claude Desktop 里用自然语言查询德国车站的实时到发
- 自建远程 MCP 服务向多个客户端提供德铁时刻数据
- 按站名、EVA 号或 DS100 代码检索德国车站

## 场景标签

 · 领域:公共交通/数据接入

## 证据(README 行号)

> L8: A Model Context Protocol server for the official Deutsche Bahn OpenBoards API. It turns departures and arrivals into
> L14: - **MCP conformance.** Official TypeScript SDK, stdio for local clients, stateless Streamable HTTP for remote opera
> L45: ## Claude Desktop

## 星数曲线

```mermaid
xychart-beta
    title "jorekai/db-timetable-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-02 18 → 2026-12-31 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `756a22279b9a` · [字段定义](../../DATASET.md)*
