# vllm-project/agentic-api

⭐ 398 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/agentic-api) · [官网](https://vllm-project.github.io/agentic-api/) · 组织维护

**为 vLLM 提供有状态 Agentic API 层的 Rust 网关**

位于 vLLM 之前的 Rust 网关，把对话状态、工具调用循环与多轮编排从客户端代码移到服务端：提供 OpenAI 兼容的 Responses API 与 Anthropic Messages API，管理历史（previous_response_id、Conversations API）、服务端工具（网页搜索、网页抓取、MCP、文件搜索、可选代码解释器）、多 agent 会话协调、后台响应、上下文压缩与 OpenTelemetry 可观测。支持 HTTP/SSE/WebSocket 传输，通过 PyPI 包或 cargo 源码构建运行，需配合 vLLM/Dynamo/SGLang 上游提供推理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 服务端管理对话状态与工具调用循环，客户端单次调用即可
- 同时提供 Responses API 与 Anthropic Messages API（/v1/messages）
- 多 agent 编排：子 agent 各自持有历史与工具，可经 previous_response_id 续接
- 网关/客户端/上游三级工具所有权模型，未知工具默认不执行

## 适用场景

- 在自己的 GPU 上用开源模型运行 Codex 会话
- 让 Claude Code 接入自托管的开放模型
- 为 agentic 应用提供有状态多轮对话与服务端工具
- 管理多 agent 会话与跨会话历史检索

## 场景标签

`多智能体` `编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Agentic API moves it server-side.** It is a Rust-native gateway that sits in front of vLLM and owns the stateful 
> L36: - ⚡ **Direct vLLM inference**: source builds can call a managed headless vLLM EngineCore through the shared Rust fr

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/agentic-api 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 361 --> 401
    line [364, 366, 367, 369, 370, 374, 376, 378, 380, 386, 389, 390, 391, 392, 393, 394, 398, 398]
```

2026-12-02 364 → 2027-01-01 398（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `52b2530b2a91` · [字段定义](../../DATASET.md)*
