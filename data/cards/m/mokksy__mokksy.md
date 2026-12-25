# mokksy/mokksy

⭐ 56 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**面向 LLM 与 agent 客户端测试的 mock 服务器，支持真实 SSE/NDJSON 流**

Mokksy 是一个带真实流式响应（SSE/NDJSON）的 HTTP mock 服务器，用于测试 LLM 与 agent 客户端。核心是一个独立 Rust 二进制，由 Java、Kotlin、TypeScript、Python 的瘦客户端注册 stub，被测的真实 provider SDK 直接请求 mock 端点。内置 OpenAI、Anthropic、Gemini（含 Vertex AI）、Ollama、A2A、MCP 六类 API 的 stub 构建器，支持 tool calls、embeddings、流中断等场景，并提供请求日志、测试作用域隔离、远程服务器模式；管理 API 无鉴权，需在可信网络使用，请求体默认限 2 MiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个独立 Rust 二进制提供 mock 服务，Java/Kotlin/TypeScript/Python 客户端注册 stub
- 支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP 六类 API，含流式与 tool calls
- 测试作用域（scope）隔离 stub 与请求日志，支持 verifyNoUnexpectedRequests
- 提供 Docker 镜像、Homebrew、Releases 压缩包与 pytest 插件

## 适用场景

- 本地测试应用中 LLM/agent API 集成而无需调用真实服务
- 模拟流式响应、tool calls、错误与截断 JSON 等边界场景
- pytest/JUnit 测试套件中隔离各测试的 stub 与请求断言

## 场景标签

 · 领域:开发者工具/测试

## 证据(README 行号)

> L20: Mokksy is a mock HTTP server with true response streaming and Server-Sent Events (SSE),
> L21: built for testing LLM and agent clients where WireMock-style mocks fall short. One standalone Rust binary serves
> L28: ## Supported APIs

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-25"]
    y-axis "stars" 52 --> 57
    line [53, 55, 56, 56]
```

2026-12-12 53 → 2026-12-25 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4e05c6946a2b` · [字段定义](../../DATASET.md)*
