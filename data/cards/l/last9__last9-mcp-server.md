# last9/last9-mcp-server

⭐ 64 · Go · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/last9/last9-mcp-server) · [官网](https://last9.io/mcp) · 组织维护

**让 AI 助手读取 Last9 生产可观测性数据的 MCP 服务器**

Last9 官方提供的 MCP 服务器，将 Claude、Cursor、Windsurf 等 MCP 客户端连接到生产环境的日志、指标、追踪、异常、数据库查询、告警与部署数据。提供托管（OAuth 接入 app.last9.io）与自托管 STDIO 两种模式；按 toolsets 划分工具组，支持只读模式、Agent Skills 安装（npx skills add）与多客户端插件包。自托管需管理员生成的 refresh token，NPM 路径要求特定 Node.js 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管模式一个 URL + OAuth 即可接入，无需安装二进制
- 自托管支持 Homebrew、NPM、多平台二进制三种安装方式
- 18+ 个 Agent Skills 覆盖查询、排障、告警、仪表盘、插桩
- 支持 toolsets 拆分与只读模式（LAST9_MCP_READ_ONLY）

## 适用场景

- 让 AI 助手在 on-call 时直接查询日志、追踪与异常数据
- 用 investigate 工具集排查延迟尖峰与错误率
- 通过 AI agent 编写告警与仪表盘

## 场景标签

 · 领域:运维/可观测性

## 证据(README 行号)

> L9: Last9 MCP Server connects Claude, Cursor, Windsurf, and any other MCP-capable AI assistant directly to your producti
> L110: ## Self-Hosted (STDIO)

## 星数曲线

```mermaid
xychart-beta
    title "last9/last9-mcp-server 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-18", "2026-12-20", "2026-12-26", "2027-01-02"]
    y-axis "stars" 61 --> 66
    line [62, 63, 64, 65, 64, 64]
```

2026-12-04 62 → 2027-01-02 64（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e3eae3ca4453` · [字段定义](../../DATASET.md)*
