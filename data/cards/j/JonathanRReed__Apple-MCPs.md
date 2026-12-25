# JonathanRReed/Apple-MCPs

⭐ 44 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/JonathanRReed/Apple-MCPs) · [官网](https://jonathanrreed.com/projects/apple-mcps/) · 个人维护

**让 AI agent 经 MCP 访问 Mac 上十个苹果应用的服务器**

一组 MCP 服务器，向 AI 应用提供对本机 Mail、Calendar、Reminders、Messages、Contacts、Notes、Shortcuts、Files、System、Maps 十个 macOS 应用的读取与操作工具，提供统一服务器与按应用拆分的独立包。安装走 uvx 一条命令，可对接 Claude Code、Codex、Claude Desktop、Cursor，并提供 read/drafts/full 三档访问级别、macOS 权限引导、doctor 检查与本地回环 HTTP bearer token 认证；仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一服务器覆盖十个 Apple 应用，另有按应用的独立包
- read/drafts/full 三档访问级别与权限引导
- 提供 .mcpb 安装包与 doctor 自检命令
- stdio 默认传输，HTTP 仅监听回环并要求 bearer token

## 适用场景

- 让 Claude Code 或 Cursor 读写日历、提醒事项和邮件草稿
- 通过 iMessage 发消息、查联系人、开地图导航
- 限制 AI 只读或只写草稿以控制应用操作权限

## 场景标签

 · 领域:AI 基础设施/MCP 工具服务

## 证据(README 行号)

> L7: MCP servers that let an AI app use Apple apps on your Mac, covering ten apps through one unified server (Apple-Tools
> L17: You need uv, Xcode Command Line Tools (`xcode-select --install`), and Python 3.11 or later. Run one command to conn

## 星数曲线

```mermaid
xychart-beta
    title "JonathanRReed/Apple-MCPs 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-21", "2026-12-25"]
    y-axis "stars" 35 --> 46
    line [36, 37, 39, 40, 41, 43, 44, 45, 44, 44]
```

2026-11-26 36 → 2026-12-25 44（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a319db0f82e5` · [字段定义](../../DATASET.md)*
