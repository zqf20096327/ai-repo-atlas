# mokksy/mokksy

⭐ 55 · Kotlin · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/mokksy/mokksy) · [官网](https://mokksy.dev) · 组织维护

**为开发者提供 LLM/Agent API 的本地 mock 服务器测试方案**

Mokksy 是一个带真实 SSE/NDJSON 流式响应的 mock HTTP 服务器，用于测试 LLM 与 Agent 客户端。核心是一个独立的 Rust 二进制 mock 引擎，通过 admin API 注册 stub，被测的真实 provider SDK 直接与其对话；提供 Java、Kotlin（多平台）、TypeScript、Python 客户端与 pytest 插件，支持测试隔离 scope、请求日志/请求校验（journal）与 plain HTTP stub。支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP 六类 API；服务器以 jar 内嵌二进制、Homebrew、Releases 归档或 cargo 源码构建等方式分发。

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

- 独立 Rust 二进制 mock 引擎，支持真实 SSE/NDJSON 流式响应
- Java/Kotlin/TypeScript/Python 四种客户端，Python 含 pytest 插件
- 支持测试隔离 scope 与请求日志、matchCount/requests 校验
- 支持 OpenAI、Anthropic、Gemini、Ollama、A2A、MCP

## 适用场景

- 本地测试 LangChain4j 等客户端的 OpenAI/Gemini 集成
- 为 LLM/Agent 集成编写含流式输出的单元测试
- 用 plain HTTP stub 测试非 LLM 的 HTTP 端点

## 场景标签

 · 领域:开发测试工具/LLM 基础设施

## 证据(README 行号)

> L19: Mokksy is a mock HTTP server with true response streaming and Server-Sent Events (SSE),
> L20: built for testing LLM and agent clients where WireMock-style mocks fall short. One standalone Rust binary serves
> L49: The mock engine is a single standalone Rust binary, `mokksy`. Tests in any language

## 星数曲线

```mermaid
xychart-beta
    title "mokksy/mokksy 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-21"]
    y-axis "stars" 52 --> 56
    line [53, 55, 55]
```

2026-12-12 53 → 2026-12-21 55（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2f6779e69001` · [字段定义](../../DATASET.md)*
