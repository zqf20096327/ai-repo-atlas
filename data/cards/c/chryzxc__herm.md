# chryzxc/herm

⭐ 62 · Swift · MIT · 推送 2026-12-04 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**Hermes Agent 的原生 macOS 伴侣应用：刘海状态、快捷回复与工作区**

基于 SwiftUI/AppKit 的原生 macOS 前端，连接本机已安装的 Hermes Agent 运行时。通过屏幕边缘刘海显示会话活动、provider 配额与审批请求，支持刘海快捷消息、连续语音模式（可打断、字幕）、聊天/代码审查/Kanban 看板/机器人管理的完整工作区，以及共享 Chromium 浏览器、iOS 模拟器与 Android 模拟器标签页。为 Hermes 功能子集，非官方社区项目，功能随已装 Hermes 版本启用。需 macOS 14+ 与 Swift 6，git clone 后 swift run 运行。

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

- 刘海常显会话状态、provider 配额与审批请求
- 连续 Voice mode：语音回复、打断与字幕
- Kanban 看板、机器人团队地图与 3D Office Preview
- 共享 agentic Chromium 浏览器，带实时光标与元素标注

## 适用场景

- 在屏幕边缘随时查看 AI agent 的进度、配额与待审批项
- 不打开主界面即可快速回复指定会话
- 用看板管理多个 agent 机器人的任务流转
- 在原生界面中审查 agent 的文件改动与 Git diff

## 场景标签

`代码审查` `聊天机器人` · 领域:编码与开发

## 证据(README 行号)

> L42: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti
> L14: Glance at the notch to see what your agents are doing and how much provider allowance remains. Send a quick message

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `e260036230a2` · [字段定义](../../DATASET.md)*
