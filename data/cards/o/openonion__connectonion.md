# openonion/connectonion

⭐ 1,581 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护 · 中文 README

**给 AI agent 提供统一命令行工具 `co`，接入邮箱/浏览器/聊天等工具与账户**

一个面向 AI agent 的 CLI harness：通过单一命令行 `co` 让 agent 访问 Gmail/Outlook、登录态浏览器、文件、聊天应用与其他 agent。机制上以 `--help` 页面作为工具发现与说明载体（无独立 schema），支持命令管道组合、写入前预览、`co audit` 帮助页评分；`co rem` 将邮件与编码会话整理为本地 Markdown 上下文页。通过 pip 或安装脚本部署，支持 macOS/Windows/Linux（co rem 每日调度仅 macOS），并有 Python 框供自建 agent。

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

- 以 `--help` 页作为 agent 的工具发现与提示机制，按需进入上下文
- 覆盖邮件/日历/聊天/社交/浏览器/文件/工单/商业服务等大量工具接入
- co rem 将邮件与编码会话连接为本地 Markdown 上下文页，支持每日调度
- 提供 co skills 将技能链接到 Claude Code/Codex，及 Python agent 框架

## 适用场景

- 让编码 agent（Claude Code/Codex）直接操作我的 Gmail、Outlook 与 Slack
- 把分散的邮件与编码会话整理成可追溯的本地上下文笔记
- 为自建 agent 提供统一的命令行工具调用接口

## 场景标签

`Agent 框架` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L20: For enterprise internal development and FDE deployments, ConnectOnion is a new architecture that replaces both MCP 
> L386: ConnectOnion is also a Python framework for building your own agents on the

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1567 --> 1582
    line [1568, 1569, 1568, 1573, 1574, 1575, 1576, 1578, 1580, 1581, 1581]
```

2026-12-03 1,568 → 2027-01-01 1,581（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `53379510a56f` · [字段定义](../../DATASET.md)*
