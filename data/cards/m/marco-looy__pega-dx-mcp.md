# marco-looy/pega-dx-mcp

⭐ 23 · JavaScript · Apache-2.0 · 推送 2026-11-02 · [GitHub](https://github.com/marco-looy/pega-dx-mcp) · 个人维护

**让 GenAI Agent 与 IDE 通过自然语言操作 Pega Infinity 应用的 MCP 服务器**

基于 Model Context Protocol 的服务器，桥接 Pega Infinity 的 DX API 与自然语言接口，使 Claude Desktop、Claude Code、Cline 等 MCP 客户端能通过对话方式执行案例创建、任务处理、附件与数据视图操作等。提供 67 个工具，分 11 类，可经环境变量按类别启停；支持 OAuth 2.1 与 PKCE 认证及基于角色的访问控制模式。Constellation DX API V2 为主要支持对象，V1 仅基础支持。项目自述为实验性质，非 Pegasystems 官方产品，不用于生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 67 个工具、11 个功能类别，可经环境变量按类别启停
- 支持 Constellation DX API V2（60+ 工具），V1 基础支持中
- OAuth 2.1 + PKCE 认证，支持启动时认证与 session-only 模式
- 兼容 Claude Desktop、Claude Code、Cline 等 MCP 客户端

## 适用场景

- 通过对话在 Pega 中创建和管理保险理赔等案例
- 让 IDE 内的 AI Agent 直接调用 Pega 案例与任务 API
- 探索企业业务流程的自然语言交互模式

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: This package transforms Pega Infinity&trade; interactions into intuitive, conversational experiences through the Mo
> L99: The Pega DX MCP Server provides **67 comprehensive tools** organized into **11 functional categories**. Each catego

## 星数曲线

```mermaid
xychart-beta
    title "marco-looy/pega-dx-mcp 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-21 23 → 2026-12-20 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f07c729967f` · [字段定义](../../DATASET.md)*
