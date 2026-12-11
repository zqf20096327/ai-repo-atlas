# Chatway-app/chatway-mcp-server

⭐ 35 · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Chatway-app/chatway-mcp-server) · [官网](https://chatway.app/) · 组织维护

**把 ChatGPT/Claude 等 AI agent 接入 Chatway 客服对话的 MCP 服务器**

Chatway 客服平台的官方 MCP 服务器，通过远程 Streamable HTTP 端点（OAuth 2.1 认证，无 API key）让 AI agent 读取与管理 Chatway 收件箱：搜索/总结会话、回复客户、分配坐席、添加内部备注、搜索知识库、整理联系人。无需安装托管，所有套餐含免费版可用；部分工具（标签、自定义数据）需付费套餐。另提供一组 Agent Skills 工作流（工单分诊、回复草拟、智能路由等），经 npx 安装，并支持 webhook 与 MCP Events 两种实时事件机制。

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

- 远程 MCP 端点，OAuth 2.1 授权，无需安装或托管
- 会话/回复/分配/联系人/知识库搜索等工具集
- 7 个 Agent Skills 预置客服工作流，npx 安装
- webhook 与 MCP Events 两种实时事件订阅方式

## 适用场景

- 让 AI 助手代为处理和回复在线客服会话
- 自动分诊未解决工单并推荐指派对象
- 结合 webhook 构建 24/7 自动客服工作流
- 用自然语言为网站安装 Chatway 组件并接入 WhatsApp/Messenger/Instagram 渠道

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L13: The Chatway MCP server connects AI agents to your Chatway inbox over the
> L24: Chatway Live Chat is an AI-powered customer support platform for live chat,
> L30: |Server URL|`https://mcp.chatway.app/mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "Chatway-app/chatway-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-12 34 → 2026-12-11 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `090363a21a06` · [字段定义](../../DATASET.md)*
