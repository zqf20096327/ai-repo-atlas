# chryzxc/herm

⭐ 65 · Swift · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**macOS 原生的 Hermes Agent 客户端与 agent 开发环境**

Herm 是 Hermes Agent 的 macOS 原生前端，本身不执行 agent，执行与会话历史留在 Hermes 后端；通过刘海（notch）入口查看 agent 活动、配额与待审批请求，提供会话聊天界面、连续语音模式、共享 Chromium 浏览器观察 agent 操作、Kanban 看板与 bots 管理、iOS/Android 模拟器标签页等。从源码用 Swift 构建运行，需本机已安装 Hermes 运行时，为非官方社区项目，功能为 Hermes 的子集。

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

- 刘海入口显示会话活动、provider 配额与待处理审批，无需打开完整工作区
- 连续语音模式：语音回复、可打断与引导、字幕
- 共享 agentic Chromium 浏览器（实时光标、元素标注）及 iOS/Android 模拟器标签
- Generative UI：回复渲染为原生表格、图表、表单与沙箱 HTML 应用

## 适用场景

- 在 Mac 上以原生界面查看并回应 Hermes agent 的提问与审批请求
- 观察 agent 操作浏览器/模拟器的过程并就地标注反馈
- 通过看板与 bots 管理多个并行 agent 任务

## 场景标签

`聊天机器人` `语音 Agent` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L10: **Herm is a native macOS companion for Hermes Agent and an agent development environment (ADE).**
> L55: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 50 --> 66
    line [51, 52, 53, 55, 56, 57, 59, 62, 64, 63, 64, 65, 65]
```

2026-11-20 51 → 2026-12-19 65（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `66593874bb46` · [字段定义](../../DATASET.md)*
