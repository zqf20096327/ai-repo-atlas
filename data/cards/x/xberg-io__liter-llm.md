# xberg-io/liter-llm

⭐ 277 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xberg-io/liter-llm) · [官网](https://docs.liter-llm.xberg.io) · 组织维护

**为多语言开发者提供统一 LLM API 客户端与代理网关**

基于 Rust 核心的统一 LLM API 客户端：一个客户端接入 382 个 provider（OpenAI、Anthropic、Google、AWS Bedrock 等），通过更换模型名切换而无需改代码，绑定分发到 Python、TypeScript、Go、Java 等 14 种语言。附带的单个 35 MB 二进制包含 OpenAI 兼容代理（22 端点）与 MCP 工具服务器，支持按成本/延迟/权重路由与自动回退、限流、缓存、成本追踪，并提供 TOML 配置与 OpenTelemetry 可观测性。provider 注册表自 litellm 引导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 382 个 provider 经单一 API 接入，构建期编译 provider 注册表
- 14 种语言原生绑定，全部基于同一 Rust 核心，另含 C/FFI 接口
- 内置 OpenAI 兼容 drop-in 代理与 MCP 工具服务器（35 MB 单二进制）
- 按成本/延迟/权重路由与自动回退，内置限流、缓存、成本追踪

## 适用场景

- 在多种语言项目中统一调用各家 LLM API
- 用 OpenAI 兼容代理替换现有 SDK 端点而不改代码
- 为 coding agent 提供 MCP 工具服务器接入 382 个 provider
- 需要多 provider 故障回退与成本追踪的网关场景

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L71: liter-llm gives you a single, consistent way to call any large language model. Reach 382 providers — OpenAI, Anthro
> L76: - **One small binary** — the client, a drop-in OpenAI-compatible proxy, and an MCP server for AI agents ship in a s
> L88: |**14 native bindings**|Rust, Python, Node.js, Go, Java, Kotlin, C#, Ruby, PHP, Elixir, Dart, Swift, Zig, WebAssemb

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/liter-llm 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2027-01-02"]
    y-axis "stars" 268 --> 278
    line [269, 270, 271, 272, 273, 274, 275, 276, 277, 277]
```

2026-12-04 269 → 2027-01-02 277（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a4030aee20dd` · [字段定义](../../DATASET.md)*
