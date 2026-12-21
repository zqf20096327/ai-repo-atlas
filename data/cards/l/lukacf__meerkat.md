# lukacf/meerkat

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**面向开发者的 Rust 多提供商 agent 运行时平台**

以 Cargo workspace 组织的开源 Rust 平台，包含 Core（agent 运行时与 rkat CLI、REST/JSON-RPC/MCP 服务器、Rust/Python/TypeScript/Web SDK）、Meta（身份、内存、路由、审批与控制台）、Connect（集成安装）与 Forge（agent 应用打包向导）四个产品。运行时统一管理 agent 执行、类型化事件、providers、工具、持久化与多 agent 编排，通过 realm 作用域管理会话、配置与凭证，内置 SQLite/JSONL 存储、持久调度、WorkGraph、Mobs 多 agent 团队与实时音视频通道。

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

- 单一 Rust 运行时统一 agent 执行、providers、工具、持久化与多 agent 编排
- 多表面接入：CLI、REST、JSON-RPC、MCP、Rust/Python/TypeScript/Web SDK
- Anthropic/OpenAI/Gemini/Azure/Copilot/自托管模型共享同一模型目录
- 持久调度、WorkGraph、审批审计与 Mobs 多 agent 团队机制

## 适用场景

- 在终端或 CI 中运行单个 agent 执行任务
- 将 agent 嵌入 Rust/Python/TypeScript 应用
- 运维随时间持续工作的多 agent 协作系统
- 通过 MCP 服务器向 MCP 客户端暴露 agent 能力

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L74: Core is the composable agent runtime: a shared runtime, not a fixed agent user

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-22 24 → 2026-12-21 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f04bb2fe3132` · [字段定义](../../DATASET.md)*
