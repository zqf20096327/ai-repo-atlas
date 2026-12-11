# xberg-io/liter-llm

⭐ 272 · Rust · MIT · 推送 2026-12-09 · [GitHub](https://github.com/xberg-io/liter-llm) · [官网](https://docs.liter-llm.xberg.io) · 组织维护

**为多语言开发者提供统一调用 174 个 LLM 提供商的单一客户端**

基于 Rust 核心的多语言 LLM API 客户端：一个客户端接入 174 个提供商，通过改模型名即可切换而无需改代码，同一核心输出到 14 种语言绑定（含 C/FFI）。附带 OpenAI 兼容的 drop-in 代理（22 个端点）与 MCP 工具服务器，打包在 35 MB 单二进制中；提供按成本/延迟/权重的路由与自动回退、限流、缓存、成本追踪、OpenTelemetry 观测。CLI 2.2.3 版本存在本地 stdio 信任与延迟凭据问题，README 建议临时用源码构建。MIT 许可。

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

- 174 个提供商编译期注册，切换仅改模型名
- 14 种语言原生绑定 + C/FFI，全部基于同一 Rust 核心
- 单二进制内含 OpenAI 兼容代理（22 端点）与 MCP 工具服务器
- 本地 LLM 支持：Ollama 原生 API 及 vLLM/llama.cpp 等兼容 API

## 适用场景

- 在多个 LLM 提供商之间切换而不重写调用代码
- 为现有 OpenAI SDK 配置代理与自动回退路由
- 为编码 Agent 提供 MCP 工具服务器接入 174 个提供商

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L71: liter-llm gives you a single, consistent way to call any large language model. Reach 174 providers — OpenAI, Anthro
> L76: - **One small binary** — the client, a drop-in OpenAI-compatible proxy, and an MCP server for AI agents ship in a s
> L90: |**Proxy & MCP server**|Drop-in OpenAI-compatible proxy (22 endpoints) and MCP tool server in a 35 MB Docker image|

## 星数曲线

```mermaid
xychart-beta
    title "xberg-io/liter-llm 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 264 --> 273
    line [265, 266, 267, 268, 269, 270, 271, 272, 272]
```

2026-11-12 265 → 2026-12-11 272（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `3b6a58de350d` · [字段定义](../../DATASET.md)*
