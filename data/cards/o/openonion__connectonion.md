# openonion/connectonion

⭐ 1,576 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护

**为 AI agent 提供统一命令行工具集的 CLI harness**

ConnectOnion 提供单一命令行 `co`，让 AI agent 通过 shell 访问其运行所需的账号与工具：邮件/日历、聊天应用、浏览器与文件、任务/工单系统、商业服务等，覆盖 Gmail、Slack、Linear 等数十个服务。核心机制是 agent 通过 `--help` 按需发现工具，无需 MCP 服务器或插件；凭证保存在本机，写操作需 `--yes` 确认。附带的 co rem 模块将邮件与编码会话上下文整理为本机 Markdown 页面。安装依赖 uv/Python 3.11+，提供 Claude Code、Codex、Cursor 的使用指南。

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

- 单一命令行 `co` 聚合数十个服务的工具命令
- agent 通过 `--help` 按需发现工具，帮助页含操作影响说明与示例
- co rem 将邮件与编码会话上下文整理为本地链接的 Markdown 页面
- 提供 Python 框架用于构建自己的 agent

## 适用场景

- 让编码 agent（如 Codex/Claude Code）直接操作我的邮箱、日历和 Slack
- 把邮件和编码会话的上下文沉淀成本地笔记，供后续任务复用
- 不装 MCP 服务器，用 shell 命令给 agent 接入各种工具

## 场景标签

`浏览器自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L350: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 11 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 1565 --> 1577
    line [1567, 1566, 1567, 1568, 1569, 1568, 1573, 1574, 1575, 1576, 1576]
```

2026-11-26 1,567 → 2026-12-25 1,576（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `84d8b2b54f2b` · [字段定义](../../DATASET.md)*
