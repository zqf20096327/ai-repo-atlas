# ConnorBritain/mssql-mcp-reader

⭐ 10 · JavaScript · MIT · 推送 2026-08-04 · [GitHub](https://github.com/ConnorBritain/mssql-mcp-reader) · 个人维护

**面向 SQL Server 的只读 MCP 服务器，安全探索数据库**

基于 Model Context Protocol 的 Microsoft SQL Server 只读服务器，提供 14 个工具：模式发现（search_schema/describe_table/list_databases 等）、表画像与关系/依赖检查、仅 SELECT 的 read_data 查询、只读脚本运行及连接测试。不包含 insert/update/delete/drop 等写操作工具。包级别为 reader 层薄封装，委托共享核心库处理连接、工具分发、审计日志与治理控制；支持多环境配置、allowedTools/deniedSchemas 等治理开关、JSON Lines 审计日志与凭据占位符。通过 npm 全局安装，配置 MCP 客户端后使用，面向分析师与审计人员。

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

- 14 个只读工具，物理排除数据修改操作
- 多环境（prod/staging/dev）配置与按环境策略
- JSON Lines 审计日志，含会话 ID 与自动脱敏
- governance 控制：allowedTools/deniedTools/requireApproval

## 适用场景

- 给 LLM 客户端接入只读数据库探索能力
- 审计人员在不授写权限的前提下查询数据库
- 按环境治理策略限制 LLM 可访问的 schema 与工具

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L6: **Read-only Model Context Protocol server for Microsoft SQL Server.**
> L12: This package is a thin wrapper around `@connorbritain/mssql-mcp-core`, which contains all shared logic, tools, and 
> L18: The core library handles all SQL Server connections, tool dispatch, audit logging, and governance enforcement.

## 星数曲线

```mermaid
xychart-beta
    title "ConnorBritain/mssql-mcp-reader 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-10 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `5413c5b4cb72` · [字段定义](../../DATASET.md)*
