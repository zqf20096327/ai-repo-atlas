# timazed/CodexKit

⭐ 34 · Swift · MIT · 推送 2026-12-01 · [GitHub](https://github.com/timazed/CodexKit) · 个人维护

**iOS/macOS 开发者的 Swift AI Agent SDK，免 API key 接入**

原生 Swift AI agent SDK，供开发者构建 iOS 与 macOS 应用：用户通过自己的 ChatGPT 账号登录驱动应用内 AI 功能，无需开发者管理 API key。内置 agent 运行时，支持流式输出、应用自定义工具（含审批控制）、SQLite（GRDB）或 Realm 会话持久化、可选本地记忆、SwiftUI 集成，以及图像输入/生成/编辑。要求 iOS 17+/macOS 14+/Swift 6.1+，非官方 OpenAI SDK，模型与用量取决于用户账号。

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

- ChatGPT 账号登录，内置集成无需 API key
- 流式响应与应用自定义工具（带审批控制）
- SQLite（GRDB）或 Realm 两种持久化适配器
- SwiftUI 集成与可选本地记忆

## 适用场景

- 在 iOS/macOS 应用中嵌入基于用户 ChatGPT 账号的 AI 对话
- 构建可读取应用数据或执行授权操作的 agent
- 需要会话持久化与可恢复对话的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: CodexKit is a native Swift AI agent SDK with streaming, app-defined tools, **SQLite or Realm** conversation persist
> L69: CodexKit runs agent orchestration inside your app: conversation state, tool execution, approvals, and persistence. 
> L32: |`CodexKit`|Agent runtime, authentication, tools, and memory APIs|

## 星数曲线

```mermaid
xychart-beta
    title "timazed/CodexKit 星数(近 4 点)"
    x-axis ["2026-11-13", "2026-11-15", "2026-11-25", "2026-12-12"]
    y-axis "stars" 33 --> 36
    line [34, 35, 34, 34]
```

2026-11-13 34 → 2026-12-12 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ecc9a620c0fd` · [字段定义](../../DATASET.md)*
