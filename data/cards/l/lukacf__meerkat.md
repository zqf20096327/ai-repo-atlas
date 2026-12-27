# lukacf/meerkat

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**为开发者提供的 Rust 多 agent 运行与编排平台**

Meerkat 是一个开源、provider 无关的 AI agent 平台，以 Cargo workspace 组织为四个产品：Core（agent 运行时，含 rkat CLI、REST/JSON-RPC/MCP 服务器和 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、审批与控制台）、Connect（agent 主导的集成安装配置）、Forge（对话式打包 agent 应用，开发者 alpha）。运行时统一管理 agent 执行、工具、持久化与多 agent 编排（mobs），内置 SQLite/JSONL/内存三种存储，支持调度、WorkGraph、审批记录与自托管 OpenAI 兼容模型。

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

- 单一代码库提供 CLI、REST、JSON-RPC、MCP 服务器与 Rust/Python/TypeScript/Web 四种 SDK
- 支持 Anthropic/OpenAI/Gemini/Azure 与 OpenAI 兼容自托管模型的统一模型目录与回退
- mobs 多 agent 团队编排：角色、预算、签名通信与可移植 Mobpack
- durable 调度、WorkGraph、审批审计记录与 Ed25519 签名

## 适用场景

- 在终端或 CI 中通过 rkat CLI 运行 agent 任务
- 在自己的 Rust/Python/Node 应用中嵌入 agent 运行时
- 运行一组协作的多 agent 系统并做调度与审批管理
- 接入自托管的 OpenAI 兼容模型服务器

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L74: Core is the composable agent runtime: a shared runtime, not a fixed agent user
> L191: - **Providers and models.** Anthropic, OpenAI, Gemini, Azure and other cloud

## 星数曲线

```mermaid
xychart-beta
    title "lukacf/meerkat 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-12-26", "2026-12-27"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-28 25 → 2026-12-27 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d7c09aabfb2f` · [字段定义](../../DATASET.md)*
