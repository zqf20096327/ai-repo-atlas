# luckeyfaraday/Athena

⭐ 34 · TypeScript · 推送 2026-10-28 · [GitHub](https://github.com/luckeyfaraday/Athena) · 个人维护

**AI 编码 agent 的本地桌面指挥室：统一启动与恢复多 agent 会话**

Electron + React + FastAPI 构建的本地桌面应用，在嵌入式终端（node-pty + xterm.js）中并排运行 shell、Codex、OpenCode、Claude Code、Athena Code、Grok 和 Hermes 会话，支持四窗格网格、原生会话历史的发现与恢复、按 workspace 分标签页管理，并提供订阅用量表盘、13 套主题与命令面板。通过内置 MCP 服务器让 Hermes 读取会话、跨窗格发消息并生成可见终端；不向项目目录写入文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单应用内嵌多 agent 终端（PTY 四窗格网格），可恢复磁盘上的原生会话历史
- MCP 服务器暴露 Athena 工具，让 Hermes 驱动工作区（读会话、发消息、生成终端）
- Claude/Codex 订阅配额多账户用量表盘与重置倒计时
- 终端/聊天双视图，聊天视图保留 Markdown 与代码块

## 适用场景

- 在同一界面并排运行多个 AI 编码 agent 并行开发
- 恢复之前在终端里做过的 Codex/Claude Code 会话继续工作
- 通过 Tailscale 在多台电脑间切换查看终端

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Athena is a local desktop workspace for running AI coding agents side by side. It gives developers one Electron app
> L60: |App type|Local desktop app for AI coding agent orchestration|
> L65: |MCP support|`mcp_server/` exposes Athena tools to Hermes|

## 星数曲线

```mermaid
xychart-beta
    title "luckeyfaraday/Athena 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-20", "2026-11-26", "2026-12-09"]
    y-axis "stars" 33 --> 36
    line [35, 34, 35, 34, 34]
```

2026-11-10 35 → 2026-12-09 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7f6537865b49` · [字段定义](../../DATASET.md)*
