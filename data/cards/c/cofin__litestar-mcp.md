# cofin/litestar-mcp

⭐ 17 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cofin/litestar-mcp) · [官网](https://cofin.github.io/litestar-mcp/) · 个人维护

**把 Litestar 路由暴露为 MCP 工具与资源的插件**

面向 Litestar 框架的 MCP 插件：开发者用 mcp_tool/mcp_resource 装饰路由，将 Litestar 应用转成 MCP 服务器，工具调用复用 ASGI 管线中的认证、guards、依赖注入与校验。还支持独立 MCP 服务器、多 Agent 运行时、后台任务与持久化工作流、A2A/ACP 协议端点，以及 OAuth 2.1 资源服务器与 OpenTelemetry 追踪等可选模块。以 Python 包分发，附 CLI 检查工具与文档站点。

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

- 将 Litestar 路由暴露为 MCP tools、resources、prompts，复用 ASGI 管线的认证与依赖注入
- 支持多 Agent 运行时、handoffs、A2A 1.0 与 ACP 协议端点
- 提供分布式 MCP 任务、持久化 DAG 工作流与排队 agent turns（可选 extras）
- CLI 支持 mcp dev --inspector 与 list-tools 检查

## 适用场景

- 把现有 Litestar API 的路由以 MCP 工具形式供 AI agent 调用
- 搭建带 OAuth 2.1 认证的多副本 MCP 服务器
- 在同一应用内实现多 Agent 协作与后台任务工作流

## 场景标签

 · 领域:LLM 基础设施/MCP 服务端

## 证据(README 行号)

> L3:  Model Context Protocol (MCP), Multi-Agent Runtime, Durable DAG Workflows, and A2A 1.0 Interoperability for Litestar
> L27: `litestar-mcp` turns Litestar routes into Model Context Protocol tools, resources, and prompts. Every tool and prom

## 星数曲线

```mermaid
xychart-beta
    title "cofin/litestar-mcp 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-09", "2026-12-13", "2026-12-30", "2026-12-31"]
    y-axis "stars" 12 --> 18
    line [13, 14, 15, 16, 17, 17]
```

2026-12-02 13 → 2026-12-31 17（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `49a67835fa7e` · [字段定义](../../DATASET.md)*
