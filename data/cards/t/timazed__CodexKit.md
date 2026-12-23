# timazed/CodexKit

⭐ 34 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/timazed/CodexKit) · 个人维护

**iOS/macOS 原生 Swift agent SDK，支持 ChatGPT 登录免 API key**

一个面向 iOS/macOS 的原生 Swift AI agent SDK：应用内嵌入 agent 编排（会话状态、工具执行、审批、持久化），通过用户的 ChatGPT 账号登录驱动模型请求，无需开发者配置 API key。提供流式与结构化输出、应用自定义工具、SQLite/Realm 会话持久化、可选本地记忆、SwiftUI 集成；推理需网络访问，账号资格与用量取决于服务方与用户账户。安装经 Xcode Swift Package Manager，另有可选 Node.js 后端执行包。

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

- ChatGPT 账号登录驱动的应用内 AI，无需 API key
- 应用自定义工具与审批控制，流式与结构化输出
- SQLite（GRDB）或 Realm 两种持久化适配器，凭证存于 Keychain
- 无需独立 app-server、CLI 或 Node 后端，纯 Swift 集成

## 适用场景

- 为自己的 iOS/macOS 应用内嵌 AI 助手而无需承担 API 费用
- 构建可调用应用数据或执行授权操作的 agent，带审批流程
- 需要跨启动恢复会话并持久化对话记录的应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: CodexKit is a native Swift AI agent SDK with streaming, app-defined tools, **SQLite or Realm** conversation persist
> L69: CodexKit runs agent orchestration inside your app: conversation state, tool execution, approvals, and persistence. 

## 星数曲线

```mermaid
xychart-beta
    title "timazed/CodexKit 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-23"]
    y-axis "stars" 33 --> 36
    line [35, 34, 34]
```

2026-11-24 35 → 2026-12-23 34（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b3b3771b7481` · [字段定义](../../DATASET.md)*
