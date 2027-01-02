# nikships/muse-cli

⭐ 294 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/nikships/muse-cli) · [官网](https://muse-cli-web.web.app) · 个人维护

**在终端访问 muse.ai 个人 AI agent 的命令行客户端**

muse-cli 是个人 muse.ai AI agent 的命令行客户端：支持终端聊天、脚本自动化，管理 side chats、feed、goals、ideas 与 sessions，无需浏览器。它直接对接 muse.ai 的 gateway 协议（HTTPS 认证 + Noise-XX 加密 WebSocket 到个人 VM）。每条命令输出 JSON，可管道给 jq、cron 与其他 AI agent；附带全屏 TUI 应用（基于 OpenTUI，需 Bun 1.3.14+，可选）和供 coding agent 调用的 agent skill。浏览器 cookie 导入在 macOS Chromium、Firefox 与 Linux/Windows Chrome（经 agent-browser）间路径不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条命令输出 JSON，可脚本化并接入其他 AI agent
- 附 agent skill，coding agent 可代为驱动 muse.ai agent
- 全屏 TUI：聊天、feed、goals、ideas、tasks、mail、files 快捷键导航
- raw 命令覆盖全部 457 个 gateway 方法

## 适用场景

- 在终端直接与个人 muse.ai agent 聊天
- 用脚本和 cron 自动化调用 agent
- 让 coding agent 帮忙查询 agent 状态和 goals

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L75: A command-line client for your personal muse.ai AI agent: chat from the terminal, automate it with scripts, and man
> L77: - **A full-screen app:** `muse-cli` opens a chat app built on OpenTUI, with your chats, feed, goals, ideas, tasks, 

## 星数曲线

```mermaid
xychart-beta
    title "nikships/muse-cli 星数(近 26 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 121 --> 309
    line [136, 138, 140, 141, 143, 157, 168, 185, 197, 214, 224, 228, 240, 245, 249, 250, 252, 254, 262, 265, 270, 273, 277, 288, 294, 294]
```

2026-12-03 136 → 2027-01-02 294（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `1f6fbe1aa772` · [字段定义](../../DATASET.md)*
