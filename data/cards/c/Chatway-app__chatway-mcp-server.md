# Chatway-app/chatway-mcp-server

⭐ 35 · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Chatway-app/chatway-mcp-server) · [官网](https://chatway.app/) · 组织维护

**Chatway 客服系统的 MCP 服务器：让 AI 代理管理客服会话**

Chatway Live Chat 平台的官方 MCP 服务器，通过远程 HTTP 端点（OAuth 2.1 认证，无需安装、托管或管理 API key）把 AI 客户端接入 Chatway 收件箱。AI 代理可检索与汇总会话、回复客户、指派代理、添加备注、搜索知识库、管理联系人及 Help Center 文章；配合 webhooks 或 MCP Events 可在收到新消息时触发代理自动回复。所有计划（含 Free）可用，部分能力需付费计划。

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

- 远程 MCP 服务器：Streamable HTTP + OAuth 2.1，无需安装托管、无 API key
- 支持会话检索、回复、指派、备注、知识库搜索与 Help Center 管理
- 提供 8 个 Agent Skills 预置工作流（工单分流、AI 回复草拟、智能路由等）
- webhooks 与 MCP Events 双通道实时事件通知

## 适用场景

- 用自然语言让 AI 助手检索、汇总并回复客户支持会话
- webhook 触发 AI 代理自动应答新到访客消息
- AI 分析支持对话、发现常见问题与知识库改进机会
- 通过 AI 助手在网站上安装并验证 Chatway 聊天组件

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: The Chatway MCP server connects AI agents to your Chatway inbox over the
> L30: |Server URL|`https://mcp.chatway.app/mcp`|
> L49: 1. Using Claude or Claude Code? Connect the official Chatway connector. Using ChatGPT or Codex? Install the officia

## 星数曲线

```mermaid
xychart-beta
    title "Chatway-app/chatway-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-10", "2026-12-20"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-21 34 → 2026-12-20 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1064ad695df3` · [字段定义](../../DATASET.md)*
