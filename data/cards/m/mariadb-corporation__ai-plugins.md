# mariadb-corporation/ai-plugins

⭐ 10 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mariadb-corporation/ai-plugins) · [官网](https://mariadb.com) · 组织维护

**为 AI 编码 agent 提供 MariaDB 一等支持的技能与 MCP 服务器插件集**

由 MariaDB 公司维护的插件仓库，为多种 AI 编码 harness 提供：①MariaDB 参考技能（ALTER TABLE 行为、向量索引、连接器选择、MySQL 迁移），无需数据库即可生效；②基于 mariadb-shell 的 MCP 服务器，让 agent 读取 schema、执行查询、EXPLAIN 分析慢查询、部署一次性沙箱实例；③命令行 shell 本体，含凭据密钥存储。安装走各 harness 的标准插件系统，MCP 服务器需一次性配置连接 URI、允许路径与迁移工具，凭据存于 secret store 使 agent 不接触密码，另有 guard 钩子阻止 agent 绕过 MCP 工具直接调用 CLI 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MariaDB 参考技能无需数据库连接即可使用
- mariadb-shell MCP 服务器：schema 读取、查询执行、EXPLAIN 分析、沙箱部署
- 凭据存于 secret store，agent 不接触密码
- guard 钩子阻止 agent 绕过 MCP 直接用命令行客户端跑 SQL

## 适用场景

- 让编码 agent 连接真实 MariaDB 查 schema、排查慢查询
- 无需安装数据库即可让 agent 部署本地测试沙箱实例
- 让 agent 辅助编写 MariaDB 风格的 DDL 或从 MySQL 迁移应用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: First-class **MariaDB** support for AI coding agents. This repo packages a
> L13: - **An MCP server** — a live connection to a MariaDB server, so the agent can
> L22: > **New to MCP?** The Model Context Protocol is a standardized interface for
> L25: Works with Claude Code, Codex, OpenCode, Pi, Hermes Agent, Cursor and GitHub Copilot in VS Code — see Installation.

## 星数曲线

```mermaid
xychart-beta
    title "mariadb-corporation/ai-plugins 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-28 10 → 2026-12-29 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `60d8ed60b537` · [字段定义](../../DATASET.md)*
