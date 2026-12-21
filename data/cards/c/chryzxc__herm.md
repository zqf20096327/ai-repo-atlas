# chryzxc/herm

⭐ 65 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/chryzxc/herm) · [官网](https://herm-desktop.vercel.app) · 个人维护

**macOS 原生 Hermes Agent 前端与 agent 开发环境客户端**

Herm 是 Hermes Agent 的非官方社区 macOS 客户端，以 SwiftUI/AppKit 构建的前端界面，agent 执行与会话历史留在 Hermes 后端。核心机制包括：屏幕边缘 notch 显示会话活动、配额与待审批请求；共享 Chromium 浏览器中查看 agent 操作并提供实时光标标注；连续语音模式、Kanban 任务板、iOS Simulator/Android Emulator 标签页、通知横幅审批（可选 Touch ID）与生成式 UI（原生表格/图表/表单）。依赖已安装在 Mac 上的 Hermes 运行时，仅覆盖其功能子集。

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

- 屏幕 notch 显示会话活动、provider 配额与审批请求
- 共享 Chromium 浏览器带实时光标与元素标注
- 连续 Voice mode 支持语音回复、打断与字幕
- Kanban 任务板与 bot 团队状态视图

## 适用场景

- 在 macOS 上通过原生界面管理 Hermes Agent 会话
- 查看并审批 agent 的工具调用与代码修改
- 通过语音与 agent 持续对话

## 场景标签

`聊天机器人` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L10: **Herm is a native macOS companion for Hermes Agent and an agent development environment (ADE).**
> L55: Herm is a **frontend for Hermes**. Agent execution and session history stay with Hermes. Herm connects to the runti
> L64: > **Herm doesn't yet do everything Hermes Agent can.** It includes a subset of Hermes features, and each one only t

## 星数曲线

```mermaid
xychart-beta
    title "chryzxc/herm 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-21"]
    y-axis "stars" 51 --> 66
    line [52, 53, 55, 56, 57, 59, 62, 64, 63, 64, 65, 65]
```

2026-11-22 52 → 2026-12-21 65（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `58550509430f` · [字段定义](../../DATASET.md)*
