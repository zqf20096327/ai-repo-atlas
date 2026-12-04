# vidaiUK/VidaiMock

⭐ 47 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/vidaiUK/VidaiMock) · [官网](https://vidaicontrol.com/developers/mock/) · 组织维护

**面向开发者的 LLM API 模拟服务器，无需真实密钥即可测试**

以 Rust 编写的 LLM API mock 服务器：在本地模拟 OpenAI、Anthropic、Gemini、Bedrock、Azure OpenAI、Vertex AI、Cohere、Mistral、Groq 等 provider 的端点与流式线协议（SSE/EventStream），支持工具调用与 agent 循环终止启发式（has_tool_result），可注入错误、延迟与乱码响应，并提供请求字段校验。提供 Docker 镜像、独立二进制、源码构建与 Rust 库四种运行方式，面向需要在 CI 或本地测试 LLM/agent 应用而不调用真实服务商的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模拟 OpenAI/Anthropic/Gemini/Bedrock 等 20+ provider 端点及其流式线协议
- 工具调用与 agent 循环终止启发式，兼容 ADK/LangGraph/LangChain 测试
- 错误注入与自定义 HTTP 状态码，返回 provider 形状的错误信封
- Docker/二进制/源码/Rust 库四种安装方式，标称基准模式 50,000+ RPS

## 适用场景

- 在 CI 中跑 agent 工作流而不消耗真实 API 费用
- 测试流式 UI 的逐 token 渲染与 SDK 解析容错
- 模拟 429/500 等错误路径验证上游错误处理

## 场景标签

 · 领域:开发工具/API 测试

## 证据(README 行号)

> L8: **Batteries-included mock server for LLM APIs and agents** — works instantly with OpenAI, Anthropic, Gemini, Bedrock
> L105: Agent frameworks wrap an LLM in a tool-calling loop: **model → tool_call → tool executes → tool_result → model → …

## 星数曲线

```mermaid
xychart-beta
    title "vidaiUK/VidaiMock 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-11-29 46 → 2026-12-04 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `a22f4909769f` · [字段定义](../../DATASET.md)*
