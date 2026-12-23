# JonathanRReed/Apple-MCPs

⭐ 44 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/JonathanRReed/Apple-MCPs) · [官网](https://jonathanrreed.com/projects/apple-mcps/) · 个人维护

**让 AI 客户端操作 macOS 应用（邮件/日历/提醒等）的 MCP 服务器**

提供十个 MCP 服务器：统一版 Apple-Tools-MCP 与 Mail、Calendar、Reminders、Messages、Contacts、Notes、Shortcuts、Files、System、Maps 的独立单应用服务器，通过 AppleScript/自动化权限让 AI 客户端创建提醒、发送消息、查日历、搜邮件、管文件、取路线。提供每应用权限指南与健康检查工具、安全模式与目录/日历白名单、undo 与操作审计文件。stdio 默认，Streamable HTTP 需回环绑定与 bearer token。需 Python 3.11+ 与 macOS，MIT 许可。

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

- 统一服务器 + 十个可单独暴露给客户端的单应用服务器
- 每应用权限指南与健康检查工具（如 mail_permission_guide、calendar_health）
- HTTP 传输强制回环绑定与 bearer token，防 DNS rebinding
- 操作记录于 actions.json 支持审计与 undo，提供 Python 工具目录与包装器

## 适用场景

- 让 Claude Code/Codex 等客户端代我创建提醒、发消息、查日历
- 生成每日/每周简报或自动分拣通信
- 只向客户端暴露单个应用的独立服务器
- 通过 Claude Desktop 的 .mcpb 扩展一键安装

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: MCP servers that let an AI client use Apple apps and macOS tools. Create reminders, send messages, check calendars, 
> L11: Requires Python 3.11+ and macOS. Uses MCP specification `2026-07-28` and Python SDK 2.x, with support for older cli

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRReed/Apple-MCPs 星数(近 11 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-23"]
    y-axis "stars" 34 --> 46
    line [35, 36, 37, 39, 40, 41, 43, 44, 45, 44, 44]
```

2026-11-24 35 → 2026-12-23 44（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `5115da853249` · [字段定义](../../DATASET.md)*
