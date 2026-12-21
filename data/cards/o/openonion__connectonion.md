# openonion/connectonion

⭐ 1,574 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/openonion/connectonion) · [官网](https://docs.connectonion.com) · 组织维护

**给 AI agent 的 CLI 工具集：用一条 `co` 命令接入邮件、浏览器与聊天工具**

ConnectOnion 提供单一命令行工具 `co`，让 AI agent 通过 shell 命令读写 Gmail、Outlook、浏览器、文件、聊天应用、任务系统等外部工具，agent 通过 `--help` 按需发现命令，无需 MCP server 或插件；上下文以本地 Markdown 页面保存（co rem），支持每日调度摘要与夜间自动任务（调度目前仅 macOS）。安装脚本基于 uv，另提供 Python 框架供自建 agent，凭据保留在本机。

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

- 一条 `co` 命令统一接入邮件、日历、聊天、浏览器与文件工具
- agent 经 `--help` 按需发现命令，帮助页含操作影响与示例
- co rem 将邮件与编码会话上下文整理为本地关联 Markdown 页面
- co audit 对 CLI 帮助页按 agent 阅读方式评分，可接入 CI

## 适用场景

- 让编码 agent 用命令行查收邮件、日历与聊天消息
- 把邮件和项目上下文整理成可追溯的本地笔记
- 夜间让 agent 自动起草回复并执行已批准的任务

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: **The agent CLI harness. CLI is all you need.**
> L20:  CLI as your harness. No MCP servers, adapters or glue: a CLI
> L243: - **Every agent already has one.** Claude Code, Codex, Cursor and any agent you

## 星数曲线

```mermaid
xychart-beta
    title "openonion/connectonion 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1564 --> 1575
    line [1565, 1567, 1566, 1567, 1568, 1569, 1568, 1573, 1574, 1574]
```

2026-11-22 1,565 → 2026-12-21 1,574（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e9c1e9b1836c` · [字段定义](../../DATASET.md)*
