# chryzxc/herm

⭐ 70 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**Hermes Agent 的原生 macOS 工作区客户端**

Herm 是面向 Hermes Agent 的原生 macOS 应用，从刘海/灵动岛查看会话状态并在需要审批时提醒；支持最多三栏并排会话、群聊与 @ 提及、语音模式（可打断、带字幕）、与 agent 共享 Chromium 浏览器、iOS/Android 模拟器标注回传、GitHub PR/Issue 审阅与分栏 diff、Kanban 任务分配、日历排程与自动化运行记录、用量成本统计。要求 macOS 14+，依赖已安装的 Hermes Agent（hermes 命令）；提供 DMG 安装包与源码构建（Swift 6）。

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

- 刘海/灵动岛显示会话审批、运行与未读状态，附 Quota 配额视图
- 最多三栏并排聊天，检查器含 Talk/Browser/Canvas/Timeline 等标签页
- 与 agent 共享 Chromium 浏览器、iOS 模拟器/Android 模拟器标注回传
- Kanban 任务、日历排程、自动化清单与成本/token 用量统计

## 适用场景

- 在 Mac 上同时跟踪多个 agent 会话并在刘海处集中审批
- 通过 PR/Issue 界面审阅 agent 产生的代码改动
- 把任务分配给不同 gateway 上的 bot 并在 Kanban 上跟踪
- 按日历排程自动化运行并查看运行历史与成本

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **Herm is a native macOS workspace for Hermes Agent.** Start a conversation from the screen edge, return to your wor
> L128: Hermes Agent runs the agents and owns sessions, profiles, memory and schedules. Herm keeps local preferences, queu
> L147: Herm is an unofficial community project, independent of Nous Research and the official Hermes Agent Desktop app. T

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23"]
    y-axis "stars" 51 --> 71
    line [52, 53, 55, 56, 57, 59, 62, 64, 63, 64, 65, 70]
```

2026-11-24 52 → 2026-12-23 70（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `647d49829d5c` · [字段定义](../../DATASET.md)*
