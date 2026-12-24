# local-falcon/mcp

⭐ 27 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/local-falcon/mcp) · [官网](https://www.localfalcon.com/features/mcp) · 组织维护

**将 Local Falcon 本地SEO/AI可见度平台接入 MCP 客户端的服务器**

Local Falcon 平台的 MCP 服务器，向 MCP 客户端开放其扫描、追踪与报告能力及已连接的 Google Business Profile。提供 63 个工具，覆盖地理网格排名扫描、活动管理、评论分析、Falcon Guard 监控、趋势/位置/关键词/竞争对手报告与 GBP 管理。推荐使用托管服务器（OAuth 2.1 认证），也可通过 npm 包在本地以 STDIO 运行（需 Node.js 20+）。使用需 Local Falcon 账户与套餐额度；ChatGPT 会话不提供三个 On-Demand 工具。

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

- 63 个 MCP 工具：扫描、活动、评论分析、监控、GBP 管理
- OAuth 2.1（PKCE、动态客户端注册）或 API key Bearer token 认证
- MCP Apps 交互式地理网格热力图组件（Google Maps + 排名图钉）
- 托管端点免安装，本地运行支持 Claude Desktop .mcpb 包

## 适用场景

- 在 Claude/ChatGPT 中运行地理网格排名扫描并读取报告
- 定时批量追踪多家门店在 Maps 与 AI 搜索平台的可见度
- 通过对话读取和管理 Google Business Profile 信息

## 场景标签

 · 领域:本地 SEO / AI 搜索可见度

## 证据(README 行号)

> L5:  An MCP (Model Context Protocol) server for the Local Falcon AI visibility and local search intelligence platform
> L17: - **MCP tools** for scanning, reporting, campaign management, competitor analysis, reviews, Falcon Guard monitoring
> L26: Most people should use the hosted server at `https://mcp.localfalcon.com`. There is nothing to install: you need a 

## 星数曲线

```mermaid
xychart-beta
    title "local-falcon/mcp 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8dc69e71add3` · [字段定义](../../DATASET.md)*
