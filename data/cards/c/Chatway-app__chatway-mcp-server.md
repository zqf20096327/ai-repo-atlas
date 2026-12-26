# Chatway-app/chatway-mcp-server

⭐ 35 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Chatway-app/chatway-mcp-server) · [官网](https://chatway.app/) · 组织维护

**将 AI agent 接入 Chatway 客服收件箱的官方 MCP 服务器**

Chatway 在线客服平台的官方 MCP 服务器，通过 Model Context Protocol（Streamable HTTP + OAuth 2.1）让 ChatGPT、Claude 等客户端读写客服会话、工单与联系人：搜索会话、回复客户、分配坐席、添加内部备注、搜索知识库、管理帮助中心文章等。无需安装或托管，全部套餐（含免费版）可用；可配合 webhooks 或 MCP Events 实现事件触发的自动化流程。另提供 8 个 Agent Skills 预置客服工作流，部分能力（标签、自定义数据、帮助中心管理）需付费套餐。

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

- 通过远程 MCP 服务器暴露会话、坐席、联系人、知识库等工具集
- 支持 ChatGPT、Claude、Gemini CLI、Codex、Cline 等多客户端接入
- 提供 8 个 Agent Skills 客服工作流，npx 一条命令安装
- webhooks 与 MCP Events 两种实时事件机制，覆盖自动回复场景

## 适用场景

- 用自然语言让 AI 助手查看、回复、分配客服会话
- 结合 webhooks 构建 24/7 自动应答的客户支持流程
- 让 AI 起草回复并由人工审核后发送
- 分析客服会话，归纳高频客户问题并改进知识库

## 场景标签

`工作流自动化` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L13: The Chatway MCP server connects AI agents to your Chatway inbox over the
> L49: 1. Using Claude or Claude Code? Connect the official Chatway connector. Using ChatGPT or Codex? Install the officia
> L102: ## Agent Skills: Ready-to-use AI Customer Support Workflows

## 星数曲线

```mermaid
xychart-beta
    title "Chatway-app/chatway-mcp-server 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-10", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-27 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `044671899fde` · [字段定义](../../DATASET.md)*
