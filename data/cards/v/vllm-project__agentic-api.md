# vllm-project/agentic-api

⭐ 369 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/vllm-project/agentic-api) · [官网](https://vllm-project.github.io/agentic-api/) · 组织维护

**vLLM 前的有状态网关，为 agentic 应用承载 Responses/Messages API**

用 Rust 编写的网关层，部署在 vLLM 等推理后端之前，把会话状态、工具调用循环与多轮编排从客户端代码移到服务端。提供 OpenAI 兼容的 Responses API 与 Anthropic Messages API，通过 previous_response_id 或 Conversations API 管理历史；网关侧执行 web search、web fetch、MCP、file search 及可选内嵌代码解释器，工具归属（网关/客户端/上游）由显式模型决定。支持 HTTP/SSE/WebSocket 传输、服务端多 agent 编排、上下文压缩与 OpenTelemetry 观测。SQLite 为默认存储，可切换 PostgreSQL；提供 PyPI 包与 cargo 源码构建。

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

- OpenAI 兼容 Responses API 与 Anthropic Messages API，服务端管理会话状态
- 网关侧工具执行：web search（You.com/Brave/Tavily/SearXNG 等）、web fetch、MCP、file search
- 显式工具归属模型：网关执行/返回客户端/透传上游三分类
- 服务端多 agent 编排、上下文压缩、HTTP/SSE/WebSocket 传输

## 适用场景

- 用自有 GPU 上的开源模型驱动 OpenAI Codex
- 让 Claude Code CLI 或 Agent SDK 接入自托管模型
- 为 agentic 应用免去重复编写客户端工具循环
- 服务端统一管理多 agent 会话历史与工具执行

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: vLLM gives you state-of-the-art inference throughput. But real agentic applications need more than raw tokens: they
> L16: **Agentic API moves it server-side.** It is a Rust-native gateway that sits in front of vLLM and owns the stateful 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/agentic-api 星数(近 18 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 330 --> 372
    line [340, 333, 345, 347, 349, 350, 351, 353, 355, 356, 357, 360, 361, 363, 364, 366, 367, 369]
```

2026-11-02 340 → 2026-12-05 369（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `c6b759a312fa` · [字段定义](../../DATASET.md)*
