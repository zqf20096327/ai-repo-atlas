# vllm-project/agentic-api

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/vllm-project/agentic-api) · [官网](https://vllm-project.github.io/agentic-api/) · 组织维护

**为 vLLM 提供有状态 agentic API 层的 Rust 网关**

vLLM 项目下的 Rust 组件：作为网关部署在 vLLM 之前，把会话状态管理、工具调用循环、多轮编排等 agentic 应用逻辑从客户端移到服务端。提供 OpenAI 兼容 Responses API 与 Anthropic Messages API，支持服务端工具（网页搜索、网页抓取、MCP、file_search、可选代码解释器）、服务端子 agent 编排、后台响应、上下文压缩、OpenTelemetry 可观测性。默认存储为 SQLite，可切换 PostgreSQL。可通过 PyPI 包运行，或 cargo 源码构建。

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

- OpenAI 兼容 Responses API 与 Anthropic Messages API，支持 HTTP/SSE/WebSocket 传输
- 服务端工具所有权模型：gateway-owned / client-owned / provider-owned 三类执行路径
- 服务端 multi-agent 编排：一次请求生成并协调带独立历史的子 agent
- PyPI 发行 Rust 网关，覆盖 Linux x86_64 与 macOS wheel

## 适用场景

- 在自己 GPU 上通过 vLLM 运行 Codex 或 Claude Code
- 为 agentic 应用统一管理对话状态与工具执行
- 用 Rust 网关替代客户端侧的多轮工具调用循环

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L14: vLLM gives you state-of-the-art inference throughput. But real agentic applications need more than raw tokens: they
> L16: **Agentic API moves it server-side.** It is a Rust-native gateway that sits in front of vLLM and owns the stateful 

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/agentic-api 星数(近 19 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 354 --> 396
    line [357, 360, 361, 363, 364, 366, 367, 369, 370, 374, 376, 378, 380, 386, 389, 390, 391, 392, 393]
```

2026-11-25 357 → 2026-12-24 393（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `433aba487090` · [字段定义](../../DATASET.md)*
