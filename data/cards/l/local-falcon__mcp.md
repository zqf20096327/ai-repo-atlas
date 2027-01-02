# local-falcon/mcp

⭐ 27 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/local-falcon/mcp) · [官网](https://www.localfalcon.com/features/mcp) · 组织维护

**让 MCP 客户端访问 Local Falcon 本地 SEO 与 AI 可见性平台的连接器**

Local Falcon 平台的 Model Context Protocol 服务器，向 MCP 客户端开放该平台的扫描、排名追踪、活动管理、竞品分析、评论分析、GBP 管理等 63 个工具。默认使用托管端点，无需安装，通过 OAuth 2.1（PKCE、刷新令牌、动态客户端注册）或 Bearer Token 认证；也支持 mcp-remote、SSE（旧版）与 STDIO 本地运行方式。提供交互式 MCP Apps 地理网格热力图组件，每个工具声明 readOnlyHint/destructiveHint/openWorldHint 注解。使用需 Local Falcon 账户与积分。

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

- 63 个 MCP 工具覆盖扫描、活动、竞品、评论、GBP 管理
- OAuth 2.1 + PKCE + 动态客户端注册，无需管理 API key
- MCP Apps 交互式地理网格热力图组件
- 每个工具声明三个 MCP 注解提示

## 适用场景

- 在 Claude/ChatGPT 中运行和管理本地排名扫描与活动
- 查看竞品分析与排名趋势报告
- 监控并操作关联的 Google Business Profile

## 场景标签

 · 领域:营销/SEO 工具

## 证据(README 行号)

> L5:  An MCP (Model Context Protocol) server for the Local Falcon AI visibility and local search intelligence platform
> L13: Local Falcon tracks how visible a business is across AI search platforms, Google Maps, and Apple Maps. This server 

## 星数曲线

```mermaid
xychart-beta
    title "local-falcon/mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-04 27 → 2027-01-02 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `729156438a62` · [字段定义](../../DATASET.md)*
