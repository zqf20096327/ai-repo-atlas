# chryzxc/herm

⭐ 65 · Swift · MIT · 推送 2026-12-15 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**给 Hermes Agent 用的原生 macOS 客户端与 agent 开发环境**

Herm 是 Hermes Agent 的原生 macOS 前端（SwiftUI/AppKit，Swift 6，需 macOS 14+），属非官方社区项目。它连接本机已安装的 Hermes 运行时，提供刘海屏入口查看会话状态、提供商配额、审批请求；支持连续语音模式、共享 Chromium 浏览器观察 agent 操作、iOS/Android 模拟器标签页、Kanban 任务看板、Git diff 审阅与生成式 UI 渲染。仅覆盖 Hermes 功能子集，特性随已装 Hermes 版本启用；agent 执行与会话历史保留在 Hermes 侧。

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

- 刘海屏（notch）显示 agent 状态、审批请求与提供商配额
- 共享 Chromium 浏览器带实时光标与元素标注，可观察 agent 浏览
- 连续语音模式支持口语回复、打断与字幕
- 原生 Kanban 看板与 iOS Simulator/Android Emulator 标签页

## 适用场景

- 在 macOS 上通过原生界面管理和查看 Hermes agent 的运行
- 从屏幕刘海快速回复或审批 agent 的请求
- 通过语音模式与 agent 持续对话
- 审阅 agent 的文件改动与仓库检查结果

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: **Herm is a native macOS companion for Hermes Agent and an agent development environment (ADE).**
> L48: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti
> L57: > **Herm doesn't yet do everything Hermes Agent can.** It includes a subset of Hermes features, and each one only t

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 15 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 48 --> 66
    line [49, 50, 51, 52, 53, 55, 56, 57, 59, 62, 64, 63, 64, 65, 65]
```

2026-11-17 49 → 2026-12-16 65（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `cc161ebcd0fd` · [字段定义](../../DATASET.md)*
