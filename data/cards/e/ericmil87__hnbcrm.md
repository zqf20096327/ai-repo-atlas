# ericmil87/hnbcrm

⭐ 13 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/ericmil87/hnbcrm) · [官网](https://hnbcrm.com) · 个人维护

**人机协作的多租户 CRM：AI 坐席与人工同管线工作**

面向同时配备人工坐席与 AI 机器人的销售/客服团队的多租户 CRM（Humans & Bots CRM），基于 React 19 + Convex 构建。核心机制包括：统一的线索管线与多渠道收件箱、人机间带完整会话历史的交接（handoff）、按组织可选的内嵌 AI Copilot（以登录用户 RBAC 身份读写 CRM、破坏性操作二次确认）、WhatsApp AI 坐席（默认人工审核的建议模式）、自托管 Whisper 语音转录与 LibreTranslate 翻译，以及提供 126 个工具的 MCP Server 供外部 agent 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 126 个工具的 MCP Server，外部 AI agent 可全量读写 CRM，已列入官方 MCP Registry
- AI Copilot 以登录用户的 RBAC 身份操作，破坏性动作走两阶段确认
- WhatsApp AI 坐席默认建议模式+人工审核，含反机器人护栏与确定性人工交接关键词
- 自托管 Whisper 语音转录（无需付费 API）与自托管 LibreTranslate 翻译

## 适用场景

- 让 AI 坐席起草 WhatsApp 回复，人工审核后发送
- 通过 MCP 让外部 AI agent 查询/操作线索、任务与日程
- 在统一收件箱中处理多渠道客户会话并在人工与 AI 间交接线索

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L13: HNBCRM (Humans & Bots CRM) is a multi-tenant CRM built for teams that combine human agents and AI bots. Leads, conv
> L18: - **AI Copilot** — In-app assistant (opt-in per org) that reads and edits the CRM as the logged-in user (their RBAC
> L31: - **MCP Server** — AI agents connect via Model Context Protocol with 126 tools for full CRM access (leads, inbox, p

## 星数曲线

```mermaid
xychart-beta
    title "ericmil87/hnbcrm 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-30 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `42e2bf4c30c2` · [字段定义](../../DATASET.md)*
