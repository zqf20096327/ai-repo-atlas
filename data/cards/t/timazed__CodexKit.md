# timazed/CodexKit

⭐ 35 · Swift · MIT · 推送 2026-12-29 · [GitHub](https://github.com/timazed/CodexKit) · 个人维护

**iOS/macOS 原生 Swift AI agent SDK，用 ChatGPT 账号登录接入**

面向 Apple 平台开发者的 Swift agent SDK：内置 agent 编排（会话状态、工具执行、审批控制、持久化），通过用户自己的 ChatGPT 账号登录发送模型请求，无需开发者管理 API key。提供流式输出、结构化输出、应用自定义工具、SQLite/Realm 两种持久化适配器、可选本地记忆与 SwiftUI 集成。需 iOS 17+/macOS 14+/Swift 6.1+/Xcode 16.3+，推理需网络访问；非官方 OpenAI SDK，模型与用量取决于用户账号。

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

- ChatGPT 账号登录接入，无需 API key
- 应用自定义工具与审批控制、有界并行工具
- SQLite（GRDB）或 Realm 会话持久化与上下文压缩
- SwiftUI 集成与 iOS/macOS 演示应用

## 适用场景

- 在 iOS/macOS 应用中嵌入基于用户 ChatGPT 账号的 AI 功能
- 构建可读取应用数据、执行授权操作的 agent
- 为会话提供可跨启动恢复的本地持久化

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: CodexKit is a native Swift AI agent SDK with streaming, app-defined tools, **SQLite or Realm** conversation persist
> L69: CodexKit runs agent orchestration inside your app: conversation state, tool execution, approvals, and persistence. 

## 星数曲线

```mermaid
xychart-beta
    title "timazed/CodexKit 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-25", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-03 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a35fe7e9e09e` · [字段定义](../../DATASET.md)*
