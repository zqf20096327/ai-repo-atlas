# chryzxc/herm

⭐ 59 · Swift · MIT · 推送 2026-11-29 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**macOS 原生客户端：在刘海处管理 Hermes Agent 会话**

面向已在本机安装 Hermes Agent 运行时的 macOS 用户，提供非官方的原生 Swift/SwiftUI 前端：屏幕边缘刘海显示会话状态、provider 配额与待审批请求，支持从刘海快捷回复、连续语音模式对话、通知栏批准/拒绝（可选 Touch ID）、Kanban 看板、Git diff 查看、生成式 UI（表格/图表/表单）等。Agent 执行与会话历史保留在 Hermes 后端，Herm 仅做界面层；功能随已安装 Hermes 版本逐步启用，非官方社区项目。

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

- 刘海常驻显示会话活动、provider 配额与提醒请求
- 连续语音模式（语音回复、打断、字幕）
- 通知横幅批准/拒绝操作，可选 Touch ID
- 真实 Hermes Kanban 看板与 Bot 分组管理

## 适用场景

- 不开终端也能盯住本机 agent 的运行进度与配额
- 从刘海快速回复或审批 agent 的请求
- 用看板管理多个 agent 任务

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L40: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti
> L14: Glance at the notch to see what your agents are doing and how much provider allowance remains. Send a quick message

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 12 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 6 --> 63
    line [10, 34, 46, 49, 50, 51, 52, 53, 55, 56, 57, 59]
```

2026-11-13 10 → 2026-11-30 59（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d6028bdca68d` · [字段定义](../../DATASET.md)*
