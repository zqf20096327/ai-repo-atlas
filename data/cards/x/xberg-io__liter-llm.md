# xberg-io/liter-llm

⭐ 273 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/xberg-io/liter-llm) · [官网](https://docs.liter-llm.xberg.io) · 组织维护

**给开发者用单一客户端统一调用 174 家 LLM 提供商**

多语言 LLM API 客户端库：以一个 Rust 内核产出 14 种语言的原生绑定（Python/TypeScript/Go/Java/Ruby/PHP 等），统一 chat() 接口覆盖 174 家提供商，切换模型只需改名。附带的 CLI 在单个 35 MB 二进制中提供 OpenAI 兼容代理（22 端点）与 MCP 工具服务器，支持按成本/延迟/权重路由、自动回退、限流、缓存、成本追踪与 OpenTelemetry 观测。MIT 许可，通过 pip/npm/cargo/Homebrew/Scoop/Docker 等渠道分发。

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

- 174 家提供商统一 API，14 种语言原生绑定加 C/FFI
- 内置 OpenAI 兼容 drop-in 代理与 MCP 工具服务器（单 35 MB 二进制）
- 按成本/延迟/权重路由与自动回退，含限流、缓存、成本追踪
- 本地模型支持：Ollama 原生 API，LM Studio/vLLM/llama.cpp 走 OpenAI 兼容接口

## 适用场景

- 项目中统一接入多家 LLM 提供商并随时切换模型
- 给已有 OpenAI SDK 代码加代理网关而不改代码
- 为 AI 编码助手提供 MCP 工具服务器与插件

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L67: **One API for every LLM — in your language, without the rewrites.**
> L71: liter-llm gives you a single, consistent way to call any large language model. Reach 174 providers — OpenAI, Anthro
> L88: |**14 native bindings**|Rust, Python, Node.js, Go, Java, Kotlin, C#, Ruby, PHP, Elixir, Dart, Swift, Zig, WebAssemb
> L90: |**Proxy & MCP server**|Drop-in OpenAI-compatible proxy (22 endpoints) and MCP tool server in a 35 MB Docker image|

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/liter-llm 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-19"]
    y-axis "stars" 265 --> 274
    line [266, 267, 268, 269, 270, 271, 272, 273, 273]
```

2026-11-20 266 → 2026-12-19 273（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `67fecda07acf` · [字段定义](../../DATASET.md)*
