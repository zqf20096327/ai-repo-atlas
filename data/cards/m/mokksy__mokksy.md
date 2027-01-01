# mokksy/mokksy

⭐ 57 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**本地 mock 服务器：替代真实 LLM API 做集成测试**

面向集成测试的本地 mock 服务器：将 OpenAI、Anthropic、Gemini、Ollama、MCP、A2A 等端点打桩，客户端 SDK 无需修改只需指向该服务器即可获得含真实 SSE/NDJSON 分块流式、工具调用、延迟与错误注入的响应。核心为独立 Rust 二进制，通过 /__mokksy/* 管理 API 注册打桩并读取请求日志，提供 TypeScript/Python/Java/Kotlin 客户端及通用 HTTP 管理 API，无需 API key。管理 API 无认证，共享部署需置于可信网络。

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

- 真实线级格式的分块流式（SSE/NDJSON），测试客户端实际解析行为
- 可打桩 HTTP 错误、慢分块、断流与断连等故障路径
- 四种语言客户端加通用 HTTP 管理 API，OpenAPI 3 文档描述
- CI 集成：GitHub Actions 的 setup-mokksy 与 pytest fixture

## 适用场景

- 本地与 CI 中对调用 LLM API 的代码做确定性集成测试
- 无需 API key 验证流式解析与工具调用处理
- 模拟慢响应、错误码等故障路径
- 对非 LLM 的任意 HTTP API 做打桩测试

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: **Mokksy** is a local mock server for integration tests of code that calls **OpenAI, Anthropic, Google Gemini,
> L134: The mock engine is one standalone Rust binary, `mokksy`. Your SDK sends requests to its mock endpoints. Your test

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 52 --> 58
    line [53, 55, 56, 57, 57]
```

2026-12-12 53 → 2027-01-01 57（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fc309baec3c0` · [字段定义](../../DATASET.md)*
