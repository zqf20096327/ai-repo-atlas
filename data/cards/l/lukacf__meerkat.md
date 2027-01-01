# lukacf/meerkat

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**Rust 编写的 agent 运行时平台：构建、托管与运营 AI agent**

开源、provider 无关的 Rust agent 平台，含四个产品：Core（agent 运行时，提供 rkat CLI、REST/JSON-RPC/MCP 服务器与 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、审批与控制台）、Connect（agent 主导的集成安装配置）、Forge（对话式打包 agent 应用，developer alpha）。Core 覆盖 agent 执行、持久化、调度、WorkGraph、多 agent 编排（mobs），使用 SQLite/JSONL 存储，Cargo workspace 组织。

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

- 一个 Rust 运行时统一 agent 执行、providers、工具、持久化与多 agent 编排
- CLI、REST、JSON-RPC、MCP 及 Python/TypeScript/Web SDK 共享同一套契约
- Anthropic、OpenAI、Gemini、Azure、Copilot 与 OpenAI 兼容自托管模型共用一个模型目录
- durable 调度、WorkGraph、审批记录与带签名的 mob 打包

## 适用场景

- 在命令行运行 agent 或嵌入自己的应用
- 运营多个协作 agent 组成的长时系统
- 通过 CLI、SDK 或 MCP 客户端接入同一 agent 会话

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L74: Core is the composable agent runtime: a shared runtime, not a fixed agent user
> L201: - **Providers and models.** Anthropic, OpenAI, Gemini, Azure and other cloud

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-26", "2026-12-30", "2027-01-01"]
    y-axis "stars" 24 --> 30
    line [25, 26, 29, 29]
```

2026-12-03 25 → 2027-01-01 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2a130af89861` · [字段定义](../../DATASET.md)*
