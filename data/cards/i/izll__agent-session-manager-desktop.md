# izll/agent-session-manager-desktop

⭐ 31 · Go · MIT · 推送 2026-12-22 · [GitHub](https://github.com/izll/agent-session-manager-desktop) · [官网](https://github.com/izll/agent-session-manager-desktop/releases) · 个人维护

**在桌面窗口集中管理多个 AI 编码代理会话的 GUI**

面向同时运行多个 AI 编码代理（Claude、Codex、Gemini、Aider、Amazon Q、OpenCode 等）的开发者，将其会话置于同一窗口的多标签终端中管理。会话承载于 tmux（Windows 为 psmux）复用器中，因此关闭窗口、重启应用甚至换机重连后可恢复现场。提供等待提醒（桌面通知与 ntfy 手机推送）、项目仪表盘（Git 状态与用量窗口）、diff 审查与逐 hunk 回滚、全局历史搜索、任务列表、远程服务器会话接入等功能。技术栈为 Wails (Go) + Svelte + xterm.js，是 agent-session-manager TUI 的图形版。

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

- 多代理多标签终端，会话存活于 tmux/psmux 复用器，可恢复与迁移
- 等待提醒收件箱：下拉直接回复 yes/no/Enter/Esc，支持 ntfy 手机推送
- 项目仪表盘展示 Git 状态与 Claude/Codex 速率限制用量
- diff 审查可逐文件、逐 hunk 回滚，支持任务列表与远程 tmux 会话

## 适用场景

- 同时跑多个 AI 编码代理时统一查看与切换
- 代理等待确认时通过桌面或手机推送及时响应
- 断网重连或换机后恢复既有代理会话
- 审查代理产生的代码改动并选择性回滚

## 场景标签

 · 领域:开发者工具/AI 编码代理管理

## 证据(README 行号)

> L5: **Run a whole team of AI coding agents from one window.**
> L24: Wails (Go) + Svelte + xterm.js.
> L61: - **Many agents, your choice** — Claude, Gemini, Aider, Codex, Amazon Q,

## 星数曲线

```mermaid
xychart-beta
    title "izll/agent-session-manager-desktop 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-31", "2027-01-02"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-04 30 → 2027-01-02 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eda78a146579` · [字段定义](../../DATASET.md)*
