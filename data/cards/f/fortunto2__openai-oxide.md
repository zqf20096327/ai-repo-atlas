# fortunto2/openai-oxide

⭐ 32 · Rust · MIT · 推送 2026-12-24 · [GitHub](https://github.com/fortunto2/openai-oxide) · [官网](https://fortunto2.github.io/openai-oxide/) · 个人维护

**给 Rust/Node/Python 开发者的 OpenAI API 客户端 SDK**

实现 OpenAI Responses API、Chat Completions 及 20+ 端点的多语言客户端 SDK，以 Rust crate 为单一核心，通过 napi-rs、PyO3、WASM 提供稳定的 Node.js、Python 与浏览器绑定。提供类型安全的 Structured Outputs、流式事件助手、WebSocket 持久连接池、函数调用提前解析、hedged 请求与 webhook 签名校验等机制。未覆盖 Evals、Graders、legacy Completions 与组织 Admin API。README 附带与 async-openai、genai 及官方 openai SDK 的基准对比。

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

- 单一 Rust 核心，Rust/Node/Python/WASM 四平台绑定均为 stable
- WebSocket 持久连接（WsPool）用于 Responses API 多轮 agent 循环
- parse::<T>() 结构化输出：从 Rust 类型自动生成 JSON schema 并反序列化
- Stream FC 提前解析：函数调用参数完成即触发本地工具执行

## 适用场景

- 在 Rust 项目中接入 OpenAI API 开发 agent 应用
- 跨平台应用（含浏览器 WASM）复用同一套 AI 客户端层
- 多轮工具调用场景下使用 WebSocket 连接降低延迟

## 场景标签

 · 领域:AI 生态/SDK与客户端

## 证据(README 行号)

> L3:  OpenAI client for Rust , Node.js , and Python . Streaming, WebSockets, structured outputs, WASM. Built for agentic 
> L14: `openai-oxide` implements the full Responses API, Chat Completions, and 20+ other endpoints with **persistent WebSo

## 星数曲线

```mermaid
xychart-beta
    title "fortunto2/openai-oxide 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-26"]
    y-axis "stars" 31 --> 34
    line [33, 32, 32]
```

2026-11-27 33 → 2026-12-26 32（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8498e0548cf3` · [字段定义](../../DATASET.md)*
