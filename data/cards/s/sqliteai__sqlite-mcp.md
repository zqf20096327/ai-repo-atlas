# sqliteai/sqlite-mcp

⭐ 26 · C · Apache-2.0 · 推送 2026-11-01 · [GitHub](https://github.com/sqliteai/sqlite-mcp) · [官网](https://sqlite.ai) · 组织维护

**让 SQLite 数据库通过 SQL 直接连接并调用 MCP 服务器工具**

以 SQLite 扩展形式集成 Model Context Protocol Rust SDK，提供 mcp_connect/mcp_call_tool 等函数与虚拟表，使用户能在 SQL 查询内连接 MCP 服务器、列出工具 schema 并调用工具，支持 Streamable HTTP 与 SSE 两种传输协议。分发渠道包括 macOS/Linux/Windows/Android/iOS 预编译二进制与 Flutter/Dart 包（sqlite_mcp），也可用 Rust 1.85+ 从源码编译。属于 SQLite AI 产品栈的一部分，另提供 SQLite Cloud 托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 函数与虚拟表两种方式调用 MCP 工具
- 支持 Streamable HTTP（默认）与 SSE（兼容旧服务器）传输
- 预编译二进制覆盖 macOS/Linux/Windows/Android/iOS
- 提供 Flutter/Dart 包供移动端加载扩展

## 适用场景

- 在 SQL 查询中直接调用已接入的 MCP 服务器工具
- 让数据库作为桥梁接入 agent 生态的工具调用
- Flutter/Dart 应用中加载 MCP 能力

## 场景标签

 · 领域:数据库/LLM基础设施

## 证据(README 行号)

> L7:  Integrates the Model Context Protocol into SQLite — connect to any MCP server and invoke its tools from inside a qu
> L30: A SQLite extension that integrates the Model Context Protocol (MCP) Rust SDK, enabling SQLite databases to connect 
> L106: ## 🔧 Transport Protocols

## 星数曲线

```mermaid
xychart-beta
    title "sqliteai/sqlite-mcp 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-06", "2026-12-22"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-23 24 → 2026-12-22 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e4aa1e520d82` · [字段定义](../../DATASET.md)*
