# lukacf/meerkat

⭐ 29 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**为开发者提供的 Rust 优先 agent 构建与运行平台**

Meerkat 是一个 provider 无关的开源 AI agent 平台，以 Rust Cargo workspace 形式交付四个产品：Core（agent 运行时，含 rkat CLI、REST/JSON-RPC/MCP 服务器与 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、审批与控制台）、Connect（agent 主导的集成发现与安装）、Forge（对话式打包 agent 应用的安装器，developer alpha）。运行时统一管理 agent 执行、类型化事件、providers、工具、持久化与多 agent 编排，内置 SQLite/JSONL 持久化、调度、WorkGraph 与 mob 多 agent 团队机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 统一 Rust 运行时覆盖 agent 执行、工具、持久化、调度与多 agent 编排
- 多语言 SDK 面：Rust/Python/TypeScript/Web(WASM)，CLI/REST/JSON-RPC/MCP 服务器
- Realm 作用域的会话、凭据绑定、调度、WorkGraph 与 mob 团队机制
- 支持 OpenAI/Anthropic/Gemini/Azure/Copilot 路由与 OpenAI 兼容自托管模型

## 适用场景

- 在命令行或 CI 中运行与自动化 agent 会话
- 将 agent 嵌入自有应用并通过 SDK 驱动运行时
- 编排多个带身份与审批的 agent 组成协作系统
- 用 Forge 对话式设计并打包一个 agent 应用

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L20: coordinated system of agents that works over time. One Rust runtime owns agent
> L74: Core is the composable agent runtime: a shared runtime, not a fixed agent user

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 24 --> 30
    line [25, 26, 29, 29]
```

2026-12-04 25 → 2027-01-02 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e179dd7b4de8` · [字段定义](../../DATASET.md)*
