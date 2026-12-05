# seuros/action_mcp

⭐ 125 · Ruby · MIT · 推送 2026-11-30 · [GitHub](https://github.com/seuros/action_mcp) · 个人维护

**为 Rails 应用提供 MCP 服务端能力的 Ruby gem**

ActionMCP 是面向生产环境 Rails 应用的 MCP 协议实现 gem，聚焦服务端并附带连接远程 MCP 服务器的客户端功能。提供 Prompt、Tool、ResourceTemplate 三个基类抽象，处理 JSON-RPC 2.0 传输、能力协商、会话管理、错误码等协议细节；支持敏感操作的同意管理、structured output、资源链接返回与基于 MCP Tasks 的异步工具执行。明确不支持 STDIO 传输，仅面向网络部署；要求 Ruby 3.4.8+/Rails 8.1.1+ 及 PostgreSQL/MySQL/SQLite3。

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

- 提供 Prompt/Tool/ResourceTemplate 基类，子类化即可暴露应用能力给 LLM
- 面向 MCP 2025-11-25 协议，含 JSON-RPC 2.0、能力协商与有状态会话管理
- 敏感工具的会话级同意管理（错误码 -32002）
- MCP Tasks 异步执行，支持进度上报与任务取消/分页

## 适用场景

- 在 Rails 应用中把业务功能以 MCP 工具/资源形式暴露给 AI 客户端
- 搭建生产环境的网络化 MCP 服务器
- 用客户端功能连接远程 MCP 服务器

## 场景标签

 · 领域:LLM 基础设施/MCP 协议

## 证据(README 行号)

> L3: **ActionMCP** is a Ruby gem focused on providing Model Context Protocol (MCP) capability to Ruby on Rails applicatio
> L23: **ActionMCP** is targeted at developers building MCP-enabled Rails applications. It simplifies the process of integ
> L52: In short, ActionMCP helps you build an MCP server (the component that exposes capabilities to AI) more quickly and 

## 星数曲线

```mermaid
xychart-beta
    title "seuros/action_mcp 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-12-05"]
    y-axis "stars" 122 --> 126
    line [125, 123, 125, 125]
```

2026-11-02 125 → 2026-12-05 125（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `35ff5b4655cd` · [字段定义](../../DATASET.md)*
