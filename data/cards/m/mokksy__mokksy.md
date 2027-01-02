# mokksy/mokksy

⭐ 57 · Kotlin · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**LLM/Agent API 的本地 mock 服务器：无 API key 测试集成**

本地运行的 mock 服务器，供对 OpenAI、Anthropic、Gemini、Ollama、MCP、A2A 及任意 HTTP API 的调用代码做集成测试。用户代码保留真实 SDK，仅将请求指向 Mokksy，获得预置响应，支持逐块 SSE/NDJSON 流、工具调用、延迟、错误与断连模拟，并记录请求事件日志供 verify 校验。内核为 Rust 二进制，提供 Java/Kotlin/TypeScript/Python 测试客户端、Admin API 与 YAML stub。文档见 mokksy.dev；Admin API 无鉴权，共享服务器需置于可信网络。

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

- 真实线格式流式输出：SSE/NDJSON 逐块发送
- 可模拟 HTTP 错误、慢分块、断流与断连等失败路径
- 支持 Webhook 回调与 WebSocket stub
- Java/Kotlin/TypeScript/Python 客户端及纯 HTTP Admin API

## 适用场景

- 为调用 LLM API 的代码编写确定性集成测试
- 在 CI 中无 API key、无网络依赖地跑测试
- 测试流式解析与失败/重试路径
- 模拟支付回调等 webhook 场景

## 场景标签

 · 领域:开发工具/软件测试

## 证据(README 行号)

> L14: **Mokksy** is a local mock server for integration tests of code that calls **OpenAI, Anthropic, Google Gemini,
> L17: you stubbed, including true **SSE and NDJSON streaming**, tool calls, delays and errors.
> L222: The mock engine is one standalone Rust binary, `mokksy`. Your SDK sends requests to its mock endpoints. Your test

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 52 --> 58
    line [53, 55, 56, 57, 57]
```

2026-12-12 53 → 2027-01-02 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `1556194a753f` · [字段定义](../../DATASET.md)*
