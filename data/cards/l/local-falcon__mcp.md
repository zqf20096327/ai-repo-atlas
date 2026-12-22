# local-falcon/mcp

⭐ 27 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/local-falcon/mcp) · [官网](https://www.localfalcon.com/features/mcp) · 组织维护

**给 MCP 客户端接入 Local Falcon 本地 SEO 与 AI 可见性平台的连接器**

以 TypeScript 和官方 MCP SDK 实现的 MCP server，远程端点为 https://mcp.localfalcon.com，共提供 63 个工具，覆盖地理网格排名扫描、活动管理、评论分析、Falcon Guard 监控、趋势/关键词/竞争对手报告，以及已连接 Google Business Profile 的读取与管理。支持 OAuth 2.1（PKCE、动态客户端注册）或 API key 作为 Bearer Token 认证；提供带 geo-grid 热力图的 MCP Apps 交互组件；可用 mcp-remote、SSE（已标注 legacy）或 STDIO 方式运行，STDIO 提供 .mcpb 一键安装包。工具依赖 Local Falcon 账户套餐与额度。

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

- 63 个 MCP 工具，覆盖扫描、活动、报告与 GBP 管理
- OAuth 2.1 + PKCE + 动态客户端注册，或 API key Bearer Token
- MCP Apps 交互式 geo-grid 热力图组件（Google Maps 渲染）
- 支持 mcp-remote / SSE / STDIO 三种接入方式，提供 .mcpb 安装包

## 适用场景

- 在 Claude 或 ChatGPT 中直接查询门店在各 AI 搜索与地图平台的排名
- 为多个门店位置创建定时扫描的排名追踪活动
- 查看并管理连接的 Google Business Profile 信息与帖文

## 场景标签

 · 领域:营销/本地搜索分析

## 证据(README 行号)

> L5:  An MCP (Model Context Protocol) server for the Local Falcon AI visibility and local search intelligence platform
> L16: Local Falcon is an AI visibility and local search intelligence platform that tracks business visibility across AI s
> L20: - **MCP tools** for scanning, reporting, campaign management, competitor analysis, reviews, Falcon Guard monitoring

## 星数曲线

```mermaid
xychart-beta
    title "local-falcon/mcp 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-02", "2026-12-22"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-23 26 → 2026-12-22 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `4667d09c5285` · [字段定义](../../DATASET.md)*
