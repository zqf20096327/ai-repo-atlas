# lukacf/meerkat

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**面向开发者的多供应商 agent 运行时平台（Rust）**

以 Rust workspace 组织的 agent 平台，包含四个产品：Core（agent 运行时，含 rkat CLI、REST/JSON-RPC/MCP 服务器与 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、审批与控制台）、Connect（集成发现安装）与 Forge（对话式打包 agent 应用，developer alpha）。运行时统一管理执行、事件、供应商、工具、持久化与多 agent 编排；内置 SQLite/JSONL 持久化，支持 realm 状态隔离、调度、WorkGraph 与 Ed25519 签名的 Mobpack。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个运行时统一 agent 执行、工具、持久化与多 agent 编排
- CLI、REST、JSON-RPC、MCP 及 Python/TypeScript/Web 多种接入面
- 通过 OpenAI 兼容服务器注册自托管模型别名
- 内置 SQLite 持久化、持久调度与审批审计记录

## 适用场景

- 在终端或 CI 中用 CLI 运行单个 agent 任务
- 在应用中通过 SDK 嵌入 agent 能力
- 编排多个共享状态与通信的协作 agent
- 接入自托管 OpenAI 兼容模型服务

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L74: Core is the composable agent runtime: a shared runtime, not a fixed agent user
> L191: - **Providers and models.** Anthropic, OpenAI, Gemini, Azure and other cloud

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 24 --> 27
    line [25, 26]
```

2026-11-27 25 → 2026-12-26 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3e5f6424c3d0` · [字段定义](../../DATASET.md)*
