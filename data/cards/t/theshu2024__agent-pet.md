# theshu2024/agent-pet

⭐ 8 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/theshu2024/agent-pet) · 个人维护 · 中文 README

**统一展示多个 AI 编码 Agent 运行状态的跨平台桌面宠物**

Monorepo 含两个包：agent-state 是 UI 无关的本地状态 SDK 与 SSE Hub，将 DeepSeek Harness、WorkBuddy、Codex、豆包工作、Claude Code、Cursor 的 hooks/events 归一化为 9 个规范阶段（含 waiting_user 等）与细粒度活动；pet-consumer 在其之上渲染 60fps 桌面宠物，macOS 用 Swift（AppKit+SwiftUI），Windows 用 .NET 8 WPF。多 Agent 可在一份画布上并排/品字/田字排布，Agent 等待授权时宠物做举手姿态。安装方式为 dsh 插件或 npm CLI 注入 hooks。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 6 种 AI Agent 的 hooks/events 归一化为 9 个规范状态阶段的 SSE 流
- 多 Agent 同屏排布（2 并排、3 品字、4 田字、5–6 网格）
- waiting_user 专属举手等待姿态提示授权需求
- npm CLI 一键注入 hooks（自动 .bak 备份）

## 适用场景

- 同时在多个 AI 编码 Agent 间工作时观察各自状态
- Agent 请求授权时通过桌面宠物及时获知
- 本地调试时通过 SSE 端口模拟多 Agent 信号

## 场景标签

 · 领域:开发者工具/桌面应用

## 证据(README 行号)

> L4: 1. **`@agent-pet/agent-state`** (`packages/agent-state`) — A **UI-agnostic universal local AI Agent state SDK & SSE 
> L11:                              │  Providers (Cordis / Hooks / Webhook)
> L54: npx agent-pet connect workbuddy   # One-click inject hooks (with .bak backup)

## 星数曲线

```mermaid
xychart-beta
    title "theshu2024/agent-pet 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 5 --> 9
    line [6, 7, 8, 8]
```

2026-12-23 6 → 2026-12-26 8（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `feaef613cd92` · [字段定义](../../DATASET.md)*
