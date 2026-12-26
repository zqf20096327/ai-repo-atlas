# local-falcon/mcp

⭐ 27 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/local-falcon/mcp) · [官网](https://www.localfalcon.com/features/mcp) · 组织维护

**给 MCP 客户端接入 Local Falcon 本地 SEO 与 AI 可见性平台的连接器**

为 Local Falcon 平台提供 MCP server，使 ChatGPT、Claude 等 MCP 客户端可调用其 63 个工具：地理网格排名扫描、活动管理、竞品分析、评论分析、Falcon Guard 监控、趋势/位置/关键词报告以及 Google Business Profile 管理。推荐使用托管服务（OAuth 2.1 + PKCE，无需 API key），也支持 Bearer token、mcp-remote、SSE 旧端点及本地 STDIO 运行（需 Node.js 20+，或安装 .mcpb 包）。使用消耗 Local Falcon 账户额度；ChatGPT 会话不提供 3 个 On-Demand 工具。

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

- 63 个 MCP 工具，覆盖扫描、活动、竞品、评论、GBP 管理
- OAuth 2.1（PKCE、动态客户端注册）或 API key Bearer token 接入
- MCP Apps 交互式地理网格热力图组件（Google Maps 排名图钉）
- 工具显式声明 readOnlyHint/destructiveHint/openWorldHint 注解

## 适用场景

- 在 Claude/ChatGPT 里直接运行本地排名扫描并查看热力图
- 定时创建排名追踪活动并管理多家门店位置
- 通过 MCP 客户端读取和编辑已关联的 Google Business Profile
- 分析评论并获取 AI 洞察报告

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  An MCP (Model Context Protocol) server for the Local Falcon AI visibility and local search intelligence platform
> L13: Local Falcon tracks how visible a business is across AI search platforms, Google Maps, and Apple Maps. This server 
> L19: - **MCP tools** for scanning, reporting, campaign management, competitor analysis, reviews, Falcon Guard monitoring

## 星数曲线

```mermaid
xychart-beta
    title "local-falcon/mcp 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-27 26 → 2026-12-26 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `31e4d32abaa3` · [字段定义](../../DATASET.md)*
