# lukacf/meerkat

⭐ 25 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/lukacf/meerkat) · 个人维护

**Rust 编写的 agent 构建与运维平台：运行、托管、编排多智能体**

以库优先的 Rust workspace 组织的开源 AI agent 平台，包含四个产品：Core（agent 运行时，含 rkat CLI、REST/JSON-RPC/MCP 服务器与 Rust/Python/TypeScript/Web SDK）、Meta（身份、记忆、路由、访问策略、审批与控制台）、Connect（agent 主导的集成发现与安装）、Forge（引导式设计打包 agent 应用的对话安装器，developer alpha）。Core 提供 agent 执行、typed events、providers、工具、持久化、运行时控制与多 agent 编排，支持 realm 作用域的会话、调度、WorkGraph 与 mob（可复用多 agent 团队）。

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

- Core 运行时统一管理 agent 执行、providers、持久化与多 agent 编排
- 四类发布渠道：Homebrew、crates.io、PyPI、npm 及各平台预编译归档
- 支持 Anthropic/OpenAI/Gemini/Azure/Copilot 及 OpenAI 兼容自托管模型的统一目录
- realm 机制作用域化会话、配置、凭据绑定、调度与审批记录

## 适用场景

- 从命令行运行单个 agent 或嵌入到自己的应用中
- 搭建长期协作的多 agent 系统（mobs）并做调度与审批
- 通过 MCP 服务器将 agent 能力暴露给 MCP 客户端
- 在浏览器/WASM 中运行会话与 mobs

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
    x-axis ["2026-11-20", "2026-11-23", "2026-12-19"]
    y-axis "stars" 23 --> 26
    line [24, 25, 25]
```

2026-11-20 24 → 2026-12-19 25（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e8a672080f9b` · [字段定义](../../DATASET.md)*
