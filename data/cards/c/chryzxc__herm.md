# chryzxc/herm

⭐ 70 · Swift · MIT · 推送 2026-12-25 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**为 Hermes Agent 提供的原生 macOS 工作区客户端**

Herm 是 Hermes Agent 的非官方原生 macOS 桌面工作区（Swift 6，MIT）：从刘海屏区域追踪 agent 运行状态并处理审批，支持多列聊天、bot 群组、语音模式、共享 Chromium 浏览器、iOS/Android 模拟器标注、GitHub PR/Issue 审查与分屏 diff、Kanban 任务、日历排程与自动化记录。本体不运行模型，由 Hermes Agent 经 gateway 执行 agent；提供 DMG 安装包与源码构建，需 macOS 14+。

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

- 刘海/顶部岛显示会话状态、provider 配额与重置时间
- 多列聊天与 Timeline 检视工具调用、子 agent 的 token 与耗时
- 共享 Chromium 浏览器与 iOS Simulator/Android Emulator 标注回传
- GitHub PR/Issue 审查、分屏 diff、Kanban 与定时自动化

## 适用场景

- 在 Mac 上集中管理多个 Hermes agent 会话与审批
- 通过分屏 diff 审查 agent 产生的 GitHub 改动
- 用日历与自动化按计划调度 agent 运行并追踪用量成本

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: **Herm is a native macOS workspace for Hermes Agent.** Start a conversation from the screen edge, return to your wor
> L134: Hermes Agent runs the agents and owns sessions, profiles, memory and schedules. Herm keeps local preferences, queu

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-23", "2026-12-26"]
    y-axis "stars" 54 --> 71
    line [55, 56, 57, 59, 62, 64, 63, 64, 65, 70, 70]
```

2026-11-27 55 → 2026-12-26 70（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `535bc2835e17` · [字段定义](../../DATASET.md)*
