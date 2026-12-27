# lukacf/meerkat

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**给开发者构建、托管和运营 AI agent 的 Rust 平台**

Meerkat 是一个开源、provider-agnostic 的 AI agent 平台，以 Rust 库形式提供。Core 是可组合的 agent 运行时，提供 rkat CLI、REST/JSON-RPC/MCP 服务器及 Rust/Python/TypeScript/Web SDK；Meta 提供身份、记忆、路由、访问策略与控制台；Connect 做 agent 主导的集成安装；Forge 以对话方式设计并打包 agent 应用。运行时支持流式调用、多 agent 编排、调度、WorkGraph、工具/MCP 集成与持久化。安装途径含 Homebrew、cargo、PyPI、npm 与各平台二进制包。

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

- 单一 Rust 运行时统一管理 agent 执行、事件、providers、工具、持久化与编排
- 提供 CLI、REST、JSON-RPC、MCP 及 Python/TypeScript/Web 多种接入面
- 支持 Anthropic/OpenAI/Gemini/Azure/Copilot 等共享同一模型目录
- 内建 SQLite/JSONL/内存三种持久化及调度、WorkGraph、审批机制

## 适用场景

- 在命令行或嵌入式应用中运行单个 agent
- 搭建多 agent 协作的长期运行系统
- 用 Python/TypeScript SDK 驱动自有应用中的 agent
- 通过 MCP 向客户端暴露 agent 能力

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L18: Meerkat is an open-source, provider-agnostic platform for AI agents. Run an
> L5:  A library-first Rust platform for building, hosting, and operating agents.
> L38: |**Meerkat Core**|`crates/`, `sdks/`|The agent runtime, with the `rkat` CLI, the REST, JSON-RPC and MCP servers, an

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9ae6c607fd4a` · [字段定义](../../DATASET.md)*
