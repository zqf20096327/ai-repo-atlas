# microsoft/postgres-mcp

⭐ 92 · MIT · 推送 2026-11-18 · [GitHub](https://github.com/microsoft/postgres-mcp) · 组织维护

**把编码 agent 安全接入 PostgreSQL 的 MCP 服务器**

微软出品的 Postgres MCP 服务器（Preview 状态），让编码 agent 通过 MCP 协议连接 PostgreSQL：生成查询与运行分析、设计 schema、诊断服务器与查询性能、CSV 数据导入、安全管理连接。连接配置存于 OS keyring，提供只读访问模式与文件路径白名单等安全机制，密钥在错误信息中被清除。以 npm 包分发，npx 直接运行，兼容任何 MCP 客户端。注意：仓库本身为入门说明包，项目源码非 MIT 开源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 MCP stdio 接入任意 MCP 客户端（Copilot/Claude Code/Cursor 等）
- 连接密码存于 OS keyring，支持只读 access_mode 与只读数据库角色
- 工具覆盖查询、DDL/DML、schema 导出、CSV 描述与批量加载、性能诊断
- 支持 Microsoft Entra ID 认证与 TLS，错误信息中的密钥会被清除

## 适用场景

- 让编码 agent 直接查询和分析我的 PostgreSQL 数据库
- 用自然语言排查数据库性能问题
- 通过 agent 设计表结构并批量导入 CSV 数据

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Connect your coding agent to PostgreSQL.** `postgres-mcp` lets you generate
> L10: compatible with any MCP client — GitHub Copilot, Claude Code, Codex, Open Code,
> L37: The server speaks MCP over stdio. Point your client at

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/postgres-mcp 星数(近 18 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-29"]
    y-axis "stars" 61 --> 94
    line [63, 64, 65, 68, 69, 71, 72, 63, 79, 85, 86, 87, 88, 89, 90, 91, 92, 92]
```

2026-10-26 63 → 2026-11-29 92（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `2e5f619ffb43` · [字段定义](../../DATASET.md)*
