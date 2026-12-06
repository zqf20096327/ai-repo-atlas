# vllm-project/agentic-api

⭐ 369 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/vllm-project/agentic-api) · [官网](https://vllm-project.github.io/agentic-api/) · 组织维护

**面向 vLLM 的有状态 Agentic API 网关（Rust）**

以 Rust 编写的网关，置于 vLLM 等推理后端之前，提供有状态的 Agentic API 层：OpenAI 兼容 Responses API、Anthropic Messages API、服务端工具（网页搜索、网页抓取、MCP、file search、可选嵌入式代码解释器）、多 agent 编排、上下文压缩、后台响应与 OpenTelemetry 可观测性。支持 HTTP/SSE/WebSocket 三种传输，默认 SQLite 存储，可切换 PostgreSQL。通过 PyPI wheel 或 cargo 源码构建运行，面向在自己 GPU 上运行开源模型并接入 Codex/Claude Code 等客户端的开发者。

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

- OpenAI 兼容 Responses API 与 Anthropic Messages API（/v1/messages）
- 服务端工具所有权模型：Gateway-owned/Client-owned/Provider-owned 三类路径
- 服务端多 agent 编排与 previous_response_id 状态续接
- PyPI wheel（Linux x86_64、macOS Intel/Apple Silicon，Python 3.10+）与 cargo 源码两种安装方式

## 适用场景

- 在自己的 GPU 上用开源模型驱动 Codex 或 Claude Code 会话
- 为 agentic 应用集中管理会话状态与工具调用循环
- 通过服务端编排运行多 agent 工作流

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L16: **Agentic API moves it server-side.** It is a Rust-native gateway that sits in front of vLLM and owns the stateful 
> L36: - ⚡ **Direct vLLM inference**: source builds can call a managed headless vLLM EngineCore through the shared Rust fr
> L110: The `agentic-api` package on PyPI bundles the Rust gateway, the

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/agentic-api 星数(近 18 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 330 --> 372
    line [333, 345, 347, 349, 350, 351, 353, 355, 356, 357, 360, 361, 363, 364, 366, 367, 369, 369]
```

2026-11-06 333 → 2026-12-06 369（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `385ab2d5fe4c` · [字段定义](../../DATASET.md)*
