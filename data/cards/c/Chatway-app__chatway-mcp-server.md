# Chatway-app/chatway-mcp-server

⭐ 35 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Chatway-app/chatway-mcp-server) · [官网](https://chatway.app/) · 组织维护

**将 AI agent 接入 Chatway 客服会话管理的 MCP 服务器**

Chatway 客服平台的官方 MCP 服务器，通过远程 Streamable HTTP 端点（OAuth 2.1 认证）让 AI 客户端读取和管理客服会话、工单与联系人：搜索/总结会话、回复客户、分配客服、添加私密备注、搜索知识库及管理帮助中心文章。无需安装或托管，所有计划（含免费版）可用，部分功能（标签、自定义数据、帮助中心管理）需付费计划。另提供可经 npx 安装的 Agent Skills 工作流包，并支持 webhook 与 MCP Events 实时事件触发。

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

- 远程 MCP 端点，OAuth 2.1 认证，无需安装托管或管理 API key
- 会话/回复/分配/联系人/知识库/帮助中心管理工具集
- 8 个预置 Agent Skills（工单分诊、回复草拟、智能路由、实时事件等）
- webhook 与 MCP Events 双通道实时事件（conversation.created、message.received 等）

## 适用场景

- 让 ChatGPT/Claude 等 AI 客户端代为处理客服会话回复与分诊
- webhook 触发 AI agent 实时自动回复访客消息
- 通过自然语言批量总结、分配、检索客服会话

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: The Chatway MCP server connects AI agents to your Chatway inbox over the
> L30: |Server URL|`https://mcp.chatway.app/mcp`|
> L20: **Available on every Chatway plan, including Free.** There is nothing to install or host and no

## 星数曲线

```mermaid
xychart-beta
    title "Chatway-app/chatway-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-25"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-26 34 → 2026-12-25 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ddf4fc14ac97` · [字段定义](../../DATASET.md)*
