# RazinAleksandr/real-app

⭐ 22 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/RazinAleksandr/real-app) · [官网](https://real-agents.dev/) · 个人维护

**为 Claude Code 与 Codex 多会话开发者提供统一管理与实时总览的桌面应用**

Real 是一款开源的 Mac/Windows 桌面应用，面向同时运行多个 Claude Code 与 Codex 会话的用户。它将所有会话集中到一个窗口，提供 Map 视图显示各会话状态（工作中/等待回答/空闲），Spaces 按根文件夹组织工作区并隔离各账户登录；AJournal 按项目保存笔记并支持语音转录拆分；手机可通过端到端加密的中继访问同一会话。可选的 Proactive 层提示被遗忘或未完成的工作，须用户确认后才发送。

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

- Map 视图按颜色显示会话状态（工作中/等待/空闲）
- Spaces 按根文件夹与账户隔离工作区，聊天与终端/VS Code 共享同一会话
- AJournal 语音笔记转录并拆分为多条、附加到项目
- iPhone 通过端到端加密中继访问同一会话

## 适用场景

- 同时运行多个 Claude Code/Codex 会话时总览谁在做什么
- 通过手机回答代理在 Mac 上提出的问题
- 在多个客户/账户之间隔离工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Real** is a free, open-source app for Mac and Windows, for people who run many Claude Code and Codex sessions at
> L55: **13:10, an answer.** Real doesn't wrap the agent in another chat. A chat opens at the question it asks, in the sam
> L90: Real is a Node server (four dependencies, no framework), a React UI and a Swift shell. CONTRIBUTING.md

## 星数曲线

```mermaid
xychart-beta
    title "RazinAleksandr/real-app 星数(近 8 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2 --> 23
    line [3, 5, 6, 12, 15, 19, 21, 22]
```

2026-12-09 3 → 2026-12-21 22（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `519d0d52d882` · [字段定义](../../DATASET.md)*
