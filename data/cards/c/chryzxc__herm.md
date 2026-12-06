# chryzxc/herm

⭐ 62 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**给 Hermes Agent 的原生 macOS 伴侣客户端，状态驻留刘海**

以 Swift 6/SwiftUI 编写的 macOS 14+ 原生应用，作为 Hermes Agent 的非官方社区前端：刘海边缘显示会话活动、provider 配额与待审批请求，支持刘海快捷回复、连续语音模式（含打断与字幕）、完整工作区（聊天、文件预览、Git diff 审查、Kanban 看板、Bot 管理）。Agent 执行与会话历史保留在本地已安装的 Hermes 运行时，Herm 仅提供原生界面。通过 git clone 与 swift run 运行，功能为 Hermes 能力子集。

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

- 刘海边缘的会话状态、配额预览与快捷回复
- 连续 Voice mode：语音回复、打断、字幕
- Kanban 看板、Bot 选择器与 agent 协作地图
- 共享 agentic Chromium 浏览器与 iOS/Android 模拟器标签页

## 适用场景

- 在 macOS 上同时看管多个 agent 会话的进度与配额
- 通过通知栏或 Touch ID 快速审批 agent 的危险操作请求
- 用语音与 agent 实时对话并随时检查其文件改动

## 场景标签

`聊天机器人` `语音 Agent` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L42: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti
> L10: **A native macOS companion for Hermes Agent, always within reach.**

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 5 --> 67
    line [10, 34, 46, 49, 50, 51, 52, 53, 55, 56, 57, 59, 62, 62]
```

2026-11-13 10 → 2026-12-06 62（+52）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b87bbd2f33e3` · [字段定义](../../DATASET.md)*
