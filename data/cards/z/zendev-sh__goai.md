# zendev-sh/goai

⭐ 254 · Go · MIT · 推送 2026-11-28 · [GitHub](https://github.com/zendev-sh/goai) · [官网](https://goai.sh/) · 组织维护

**给 Go 开发者的统一 LLM SDK，一个 API 接 25+ 提供商**

面向 Go 语言的 AI 应用开发 SDK，提供 8 个核心函数（文本/对象生成与流式、嵌入、图像与视频生成），统一封装 25+ 模型提供商。关键机制包括：基于 Go 泛型从类型反射生成 JSON Schema 的结构化输出、带 MaxSteps 的自动工具循环、支持 stdio/HTTP/SSE 与 OAuth 2.1+PKCE 的 MCP 客户端、Langfuse 与 OpenTelemetry 可观测性集成。核心依赖仅 oauth2 与 websocket，要求 Go 1.25+，通过 go get 安装。README 含与 Vercel AI SDK 的基准测试数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个核心函数：GenerateText/StreamText/GenerateObject/StreamObject/Embed/EmbedMany/GenerateImage/GenerateVideo
- 25+ 提供商统一 API，含 Ollama、vLLM、llama.cpp 本地后端与通用 OpenAI 兼容接入
- MCP 客户端支持 stdio/HTTP/SSE 与 OAuth 2.1+PKCE 远程服务器
- 10 个生命周期钩子与 Langfuse/OTel 追踪集成

## 适用场景

- 在 Go 服务中统一接入多家 LLM 提供商
- 构建带工具调用循环的 AI Agent 应用
- 通过 MCP 让模型使用外部工具
- 需要流式输出与结构化 JSON 输出的生成功能

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6:  Go SDK for building AI applications. One SDK, 25+ providers, MCP support.
> L37: - **8 core functions**: `GenerateText`, `StreamText`, `GenerateObject[T]`, `StreamObject[T]`, `Embed`, `EmbedMany`,
> L49: - **MCP client**: Connect to any MCP server (stdio, HTTP, SSE), auto-convert tools for use with GoAI

## 星数曲线

```mermaid
xychart-beta
    title "zendev-sh/goai 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 240 --> 256
    line [241, 242, 243, 244, 245, 246, 249, 251, 252, 253, 254, 255, 254, 254]
```

2026-11-27 241 → 2026-12-26 254（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e38933a6e892` · [字段定义](../../DATASET.md)*
