# mokksy/mokksy

⭐ 55 · Kotlin · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/mokksy/mokksy) · [官网](http://mokksy.github.io/mokksy/) · 组织维护

**本地模拟 LLM 与 Agent API 的 mock 服务器，用于集成测试**

Mokksy 是一个带真实 SSE/NDJSON 流式响应的 mock 服务器，模拟 OpenAI、Anthropic、Gemini、Ollama 与 A2A 协议的接口，供测试和开发时替代真实服务调用。核心是单个 Rust 二进制服务器，通过 admin API 注册 stub，支持延迟、流式分帧、请求日志与测试隔离 scope；提供 Java、Kotlin Multiplatform、TypeScript 客户端，JVM 用户可直接通过 jar 内嵌服务器无需单独安装。支持 chat、embeddings、moderation、工具调用 mock，以及普通 HTTP stub。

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

- 单 Rust 二进制 mock 引擎，支持 SSE/NDJSON 真实流式响应
- 模拟 OpenAI/Anthropic/Gemini/Ollama/A2A 五类接口
- Java/Kotlin/TypeScript 三种客户端，JVM 客户端 jar 内含服务器
- scope 测试隔离与请求日志、stub 匹配优先级机制

## 适用场景

- 在 CI 中测试 LLM/Agent 集成而不调用真实 API
- 本地开发联调 A2A 协议服务
- 测试 SDK 对流式 SSE/NDJSON 响应的处理
- 模拟边界情况如截断 JSON、延迟、错误响应

## 场景标签

 · 领域:开发工具/测试

## 证据(README 行号)

> L17: Mokksy is a mock server with support for response streaming and Server-Sent Events (SSE).
> L18: This repository mocks LLM and agent APIs with it, for tests and development.

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-18"]
    y-axis "stars" 52 --> 56
    line [53, 55, 55]
```

2026-12-12 53 → 2026-12-18 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4bce7a4f2307` · [字段定义](../../DATASET.md)*
