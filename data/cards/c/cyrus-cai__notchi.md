# cyrus-cai/notchi

⭐ 43 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/cyrus-cai/notchi) · [官网](https://notch.website/) · 个人维护

**macOS 刘海中的个人 AI 助手，数据本地可控**

Notchi 是一款开源的 macOS 菜单栏/刘海位应用，提供问答（可联网搜索）、追问续接、统一对话线程与上下文记忆、提醒事项写入、图表化回答，以及把项目任务交给 Codex、Claude Code、Cursor 等编码 Agent 的入口；还能调用 Mac 系统命令自行完成任务。数据方面聊天与记忆保存在本地，无需注册，用户自带模型 provider 的 key 直连，Settings 中可审计发出的模型、语音输入、更新及 Telegram/飞书请求。通过 Homebrew cask 安装，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话、记忆与聊天数据保留在本地 Mac，无需注册
- 自带 key 直连模型 provider，请求可在 Settings→Audit 中审计
- 提醒事项识别（含时间的行转入 Reminders）与图表化回答
- 可把项目移交给 Codex / Claude Code / Cursor 等 Agent 并运行系统命令

## 适用场景

- 在 Mac 刘海处随手提问并联网搜索答案
- 用一句话把带时间的待办写入系统提醒事项
- 把一个项目文件夹交给编码 Agent 跑任务
- 需要一个数据不出本机、可审计请求的个人 AI 入口

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: **Your personal AI, 100% in your control.** Born in the Mac notch — now beyond it.
> L46: **Agents** — Hand a project to Codex, Claude Code or Cursor
> L56: - **Local data** — Chats and memory stay on your Mac

## 星数曲线

```mermaid
xychart-beta
    title "cyrus-cai/notchi 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-21", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 38 --> 44
    line [39, 40, 41, 42, 43, 43]
```

2026-12-04 39 → 2027-01-02 43（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bac30afbfb7a` · [字段定义](../../DATASET.md)*
