# mokksy/mokksy

⭐ 56 · Kotlin · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**面向 LLM 与 agent 客户端测试的本地 mock HTTP 服务器**

Mokksy 是一个带真实 SSE/NDJSON 流式响应的 mock HTTP 服务器，用于测试调用 LLM 与 agent API 的客户端代码：一个独立的 Rust 二进制提供 mock 端点，Java/Kotlin/TypeScript/Python 薄客户端通过管理 API 注册 stub，被测的真实 provider SDK 直接访问 mock 端点。支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP 的 chat、流式、工具调用与 embeddings 端点，提供请求日志、测试隔离 scope、请求断言与 stub 校验。管理 API 无鉴权，仅限可信网络使用；请求体默认上限 2 MiB。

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

- 单个 Rust 二进制服务器 + 四语言（Java/Kotlin/TS/Python）客户端注册 stub
- 支持 OpenAI/Anthropic/Gemini/Ollama/A2A/MCP 六类 API 的流式 mock
- 请求日志记录每次请求的匹配 stub 与原因，支持 matchCount/requests 断言
- scope 机制实现测试间 stub 与请求日志隔离

## 适用场景

- 本地测试应用的 OpenAI/Anthropic SDK 集成而不调用真实 API
- 为 LangChain4j 等 LLM 客户端代码编写流式响应的单元测试
- mock A2A/MCP 协议端点验证 agent 间交互逻辑
- 模拟错误响应与截断 JSON 做负向测试

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L19: Mokksy is a mock HTTP server with true response streaming and Server-Sent Events (SSE),
> L20: built for testing LLM and agent clients where WireMock-style mocks fall short. One standalone Rust binary serves
> L27: ## Supported APIs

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cd113f90a683` · [字段定义](../../DATASET.md)*
