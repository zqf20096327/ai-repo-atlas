# mokksy/mokksy

⭐ 56 · Kotlin · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**本地 LLM/Agent API mock 服务器：无 key 测试流式集成**

面向集成测试的本地 mock 服务器：代码继续使用真实 SDK（OpenAI 客户端、LangChain4j、Spring AI 等），只需把端点指向 Mokksy，即可获得预先 stub 的响应，包括逐块发送的真实 SSE/NDJSON 流、工具调用、延迟与错误路径（HTTP 错误、慢块、断流、断连）。核心是单个 Rust 二进制 mokksy，通过 OpenAPI 描述的 /__mokksy/* 管理 API 注册 stub 与读取请求日志；提供 Java、Kotlin、TypeScript、Python 客户端及 pytest 插件，也可用 Docker 或 brew 独立运行。管理 API 无鉴权，共享部署需置于可信网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP API 的 stub 与真实 SSE/NDJSON 流式
- 无需 API key，测试本地确定性地运行于 CI
- 提供 Java/Kotlin/TypeScript/Python 客户端与通用 HTTP 管理 API
- 支持错误注入：HTTP 错误、慢块、断流与断连

## 适用场景

- 在不调用真实付费 API 的情况下测试 LLM 集成代码
- 在 CI 中确定性地模拟流式响应与失败路径
- 验证客户端对实际线格式与流式分块的解析行为

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L14: **Mokksy** is a local mock server for integration tests of code that calls **OpenAI, Anthropic, Google Gemini,
> L123: The mock engine is one standalone Rust binary, `mokksy`. Your SDK sends requests to its mock endpoints. Your test
> L157: Mokksy is licensed under the Apache License 2.0. Mokksy Pro is commercially licensed.

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-26"]
    y-axis "stars" 52 --> 57
    line [53, 55, 56, 56]
```

2026-12-12 53 → 2026-12-26 56（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `404bdeb00fd0` · [字段定义](../../DATASET.md)*
