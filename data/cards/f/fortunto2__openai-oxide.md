# fortunto2/openai-oxide

⭐ 32 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/fortunto2/openai-oxide) · [官网](https://fortunto2.github.io/openai-oxide/) · 个人维护

**OpenAI API 的 Rust 客户端库，附 Node.js/Python 绑定**

实现 OpenAI Responses API、Chat Completions 及 20+ 端点的多语言 SDK：Rust 为核心，通过 napi-rs 与 PyO3 提供 Node.js/Python 绑定，可编译为 WASM 运行于浏览器与 Cloudflare Workers。提供类型安全 Structured Outputs、流式事件聚合、Responses API 持久 WebSocket 连接池、函数调用提前解析、冗余请求对冲与 HMAC webhook 验签。未覆盖 Evals、Graders、Skills、legacy Completions 与组织 Admin API。MIT 许可，发布于 crates.io/npm/PyPI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Responses API、Chat Completions 等 20+ 端点，类型来自自动同步的 openai-types crate（1100+ 类型）
- Responses API 持久 WebSocket 连接池与函数调用提前解析
- 通过 schemars 从 Rust 类型自动生成 JSON schema 并反序列化（parse::<T>()）
- 同一 Rust 核心输出 Rust/Node.js/Python/WASM 四平台包，iOS/Android 绑定计划中

## 适用场景

- 在 Rust/Node/Python 项目中调用 OpenAI API 并使用结构化输出与函数调用
- 构建需要长时间运行、多轮工具调用的 agent 工作流
- 在浏览器或 Cloudflare Workers 等边缘环境经 WASM 调用 OpenAI API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L14: `openai-oxide` implements the full Responses API, Chat Completions, and 20+ other endpoints with **persistent WebSo
> L3:  OpenAI client for Rust , Node.js , and Python . Streaming, WebSockets, structured outputs, WASM. Built for agentic 
> L36: The Rust crate is the single source of truth. Bindings for other platforms are thin wrappers:

## 星数曲线

```mermaid
xychart-beta
    title "fortunto2/openai-oxide 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-30"]
    y-axis "stars" 31 --> 34
    line [33, 32, 32]
```

2026-12-01 33 → 2026-12-30 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `9c4083df2ee5` · [字段定义](../../DATASET.md)*
