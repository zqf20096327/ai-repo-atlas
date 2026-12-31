# joshrotenberg/tower-mcp

⭐ 14 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/joshrotenberg/tower-mcp) · [官网](https://docs.rs/tower-mcp) · 个人维护

**Rust 的 MCP 协议实现库：基于 Tower 构建服务器与客户端**

一个 Rust crate，将 MCP 服务器实现为 tower::Service，使 tracing、超时、限流、鉴权等标准 Tower 中间件可通过 .layer() 组合到服务器或单个工具上。同一 router 支持 stdio、HTTP/SSE、WebSocket、Unix socket 等传输，HTTP/WebSocket 传输为 axum router，可挂载到现有 axum 应用。实现 2025-03-26 至 2026-07-28 多个协议版本，支持工具、资源、提示、sampling、OAuth 2.1、多服务器聚合代理、技能扩展等；另提供无依赖的 tower-mcp-types 类型包与客户端传输。MIT OR Apache-2.0 双许可，MSRV 1.90。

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

- MCP 服务器即 tower::Service，标准 Tower 中间件按层组合
- 同一 router 支持 stdio/HTTP/SSE/WebSocket/Unix socket 传输
- 实现 2025-03-26、2025-06-18、2025-11-25 及可选 2026-07-28 协议版本
- 官方 MCP conformance 套件在每个 PR 上运行并通过

## 适用场景

- 用 Rust 构建 MCP 服务器并向 LLM 客户端暴露工具
- 将 MCP 能力以 axum 路由形式挂载到现有 HTTP 服务
- 通过 McpProxy 聚合多个 MCP 服务器
- 作为 MCP 客户端连接其他 MCP 服务器（stdio/HTTP/WebSocket/子进程）

## 场景标签

 · 领域:LLM 基础设施/MCP 协议实现

## 证据(README 行号)

> L12: A Model Context Protocol (MCP) implementation for Rust
> L13: built on Tower.
> L15: An MCP server is a `tower::Service`, so standard tower middleware (tracing, metrics,

## 星数曲线

```mermaid
xychart-beta
    title "joshrotenberg/tower-mcp 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-13", "2026-12-31"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-02 13 → 2026-12-31 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f2d53d8e3f9b` · [字段定义](../../DATASET.md)*
