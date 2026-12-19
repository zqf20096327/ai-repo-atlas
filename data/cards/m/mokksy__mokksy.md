# mokksy/mokksy

⭐ 55 · Kotlin · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/mokksy/mokksy) · [官网](http://mokksy.github.io/mokksy/) · 组织维护

**本地 mock 服务器：测试 LLM/agent 客户端的 SSE/NDJSON 流式响应**

Mokksy 是带真实 SSE/NDJSON 流式的 mock HTTP 服务器，核心为单个独立 Rust 二进制，测试时真实 provider SDK 指向 mock 端点，薄客户端通过管理 API 注册 stub。支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP 六类 API 的聊天、流式、工具调用、embeddings 等特性；提供 Java/Kotlin/TypeScript/Python 客户端与 pytest 插件，含请求日志、测试隔离 scope、请求 journal 与 OpenAPI 管理接口。管理 API 无认证，需置于可信网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单个独立 Rust 二进制承载 mock 引擎，多语言薄客户端注册 stub
- 支持 OpenAI/Anthropic/Gemini/Ollama/A2A/MCP 的同步与 SSE/NDJSON 流式响应
- 测试隔离 scope、请求 journal 与未匹配请求检查
- Python pytest 插件与 TypeScript/Java/Kotlin 客户端

## 适用场景

- 在 CI 中离线测试调用 OpenAI/Anthropic 等 SDK 的代码
- 验证 agent 客户端对 SSE 流式与工具调用消息的处理
- 对被测服务做延迟、截断 JSON 等异常响应的负向测试

## 场景标签

 · 领域:开发测试工具/LLM 基础设施

## 证据(README 行号)

> L19: Mokksy is a mock HTTP server with true response streaming and Server-Sent Events (SSE),
> L21: the mocks; thin Java, Kotlin, TypeScript and Python clients register stubs, and the real provider SDK under test ta
> L27: ## Supported APIs

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-19"]
    y-axis "stars" 52 --> 56
    line [53, 55, 55]
```

2026-12-12 53 → 2026-12-19 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `9ba769cc2506` · [字段定义](../../DATASET.md)*
