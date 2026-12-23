# asheshgoplani/agent-deck

⭐ 1,438 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/asheshgoplani/agent-deck) · [官网](https://discord.gg/e4xSs6NBN8) · 个人维护

**AI 编码 agent 的终端会话管理器：一个 TUI 管理多个 harness**

用 Go 编写的单二进制工具，通过 tmux 在同一界面并列运行多个 AI agent harness（Claude Code、Codex、Gemini CLI、OpenCode 等），提供终端 TUI、CLI 与 Web UI 三种入口。支持按键切换会话、通过 session send/handoff 在 agent 间传递任务、让 agent 启动新 agent、克隆对话分支；conductor 长驻 agent 可经 Telegram/Slack/Discord/Mattermost 汇报；支持 SSH 远程主机与手机浏览器访问，每个会话可配置 git worktree、MCP 服务器与 skills。当前为 research preview，安全由用户自行负责，运行依赖 tmux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一个界面并列运行多种 agent harness，按键切换并实时预览状态
- session send/handoff 在 agent 之间传递任务与携带对话上下文
- conductor agent 监视其他会话并经 Telegram/Slack/Discord/Mattermost 汇报
- SSH 远程主机与 Web UI/手机布局访问，自动更新

## 适用场景

- 在同一个项目上让 Claude Code 规划、Codex 实现、Gemini CLI 评审
- 在多个 AI 编码会话间快速切换并互相移交任务
- 通过手机或浏览器查看并管理远程机器上的 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Agent Deck is a research preview for orchestrating agent harnesses: Claude Code, Codex, Gemini CLI, Antigravity, Op
> L19: - **Run several harnesses on one project.** Claude Code plans, Codex builds, Gemini CLI reviews, each in its own se

## 星数曲线

```mermaid
xychart-beta
    title "asheshgoplani/agent-deck 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 1279 --> 1452
    line [1293, 1295, 1308, 1309, 1317, 1328, 1335, 1340, 1345, 1348, 1355, 1359, 1366, 1371, 1382, 1385, 1387, 1392, 1394, 1400, 1406, 1411, 1419, 1425, 1427, 1430, 1438]
```

2026-11-24 1,293 → 2026-12-23 1,438（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `9a81bb5145a5` · [字段定义](../../DATASET.md)*
