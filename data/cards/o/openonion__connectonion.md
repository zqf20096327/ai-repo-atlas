# openonion/connectonion

⭐ 1,576 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护

**给 AI agent 一个统一命令行 co，接入邮件/浏览器/聊天等工具**

ConnectOnion 提供单一命令行工具 co，将 Gmail、Outlook、已登录浏览器、文件、聊天应用、issue 追踪器等工具暴露给 AI agent 使用；agent 通过 --help 按需发现命令，凭据保存在本机，敏感写入需预览确认。附带 co rem 功能：将邮件与编码会话的上下文整理为本机 Markdown 笔记页并保持更新。支持从 Claude Code、Codex、Cursor 等 agent 调用，并提供 Python 框架用于构建自有 agent。co rem 的每日调度目前仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单命令行 co 聚合邮件、日历、浏览器、聊天、issue 等多类工具
- agent 通过 --help 按需发现命令，帮助页即提示词
- co rem 将邮件与编码会话上下文整理为本机链接 Markdown 页
- 提供 co audit 对 CLI 帮助页做 agent 适配性评分

## 适用场景

- 让 Claude Code/Codex 等 agent 直接读写我的邮箱、日历和 Slack
- 在本地维护项目与联系人上下文供后续任务复用
- 把 MCP 服务器的工具包装成命令行供 agent 调用

## 场景标签

`浏览器自动化` `知识库管理` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L20:  CLI as your harness. No MCP servers, adapters or glue: a CLI
> L243: - **Every agent already has one.** Claude Code, Codex, Cursor and any agent you

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1565 --> 1577
    line [1567, 1566, 1567, 1568, 1569, 1568, 1573, 1574, 1575, 1576]
```

2026-11-25 1,567 → 2026-12-24 1,576（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `682698d912b6` · [字段定义](../../DATASET.md)*
