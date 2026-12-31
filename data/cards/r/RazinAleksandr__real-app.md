# RazinAleksandr/real-app

⭐ 56 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/RazinAleksandr/real-app) · [官网](https://real-agents.dev/) · 个人维护

**给多会话编码 agent 用户统一管理 Claude Code/Codex 的桌面应用**

Real 是一款运行于 Mac 与 Windows 的开源桌面应用，将 Claude Code、Codex、Qwen Code、Kimi Code、OpenCode 等编码 agent 会话集中到一个窗口，每个会话仍是终端可直接打开的正常 session。核心机制：Map 视图按 Space/项目/会话展示谁在工作、谁在等待回复；Proactive 层提示被遗忘或半成品的工作，需用户确认才发送；AJournal 按项目保存可被 agent 读取的笔记，支持语音转录；手机端通过端到端加密与 Mac 共享同一会话。Windows 缺少部分功能，多数 branch/多账户能力仅限 Claude Code 与 Codex。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Map 视图集中展示多 Space、多 agent 会话状态（工作/等待/空闲）
- 会话不另起聊天层，可直接在终端与 VS Code 打开同一 Claude Code session
- AJournal 项目笔记支持语音录制、转录与拆分，agent 可读取
- 支持 Anthropic 兼容 API 接入 DeepSeek、Kimi、GLM、Qwen 等提供商

## 适用场景

- 同时运行多个编码 agent 会话时统一查看谁需要回复
- 在手机上回复 Mac 上正在运行的 agent 会话
- 按客户/项目划分 Space，隔离各自的 agent 账户与工作目录

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Real** is a free, open-source app for Mac and Windows, for people who run many coding-agent sessions at once:
> L6: Claude Code, Codex, Google Antigravity, Qwen Code, Kimi Code and OpenCode. They are in one window, and every chat st
> L65: **13:10, an answer.** Real doesn't wrap the agent in another chat. A chat opens at the question it asks, in the age

## 星数曲线

```mermaid
xychart-beta
    title "RazinAleksandr/real-app 星数(近 15 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 61
    line [3, 5, 6, 12, 15, 19, 21, 22, 31, 40, 42, 43, 44, 52, 56]
```

2026-12-09 3 → 2026-12-31 56（+53）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1c2b2c74fa28` · [字段定义](../../DATASET.md)*
