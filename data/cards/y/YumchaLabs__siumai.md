# YumchaLabs/siumai

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/YumchaLabs/siumai) · [官网](https://docs.rs/siumai) · 组织维护

**Rust 多 LLM 提供商统一 SDK 与 agent 运行时**

类型安全的 Rust 库，为 30+ 提供商提供统一 API，覆盖语言、嵌入、图像、语音、转录、重排、视频等 8 类模型契约，并内置 Agent 执行引擎：工具宏、结构化输出、RunBudget/StopWhen、中间件、跨提供商 failover 与离线 mock 测试。通过 feature gate 按需启用提供商；支持 Axum 服务端协议投影（Vercel AI SDK、OpenAI、Anthropic、Gemini 流格式）与 MCP 会话接入。要求 Rust 1.95+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 类模型家族契约（Language/Embedding/Image/Speech/Transcription/Rerank/Video 等）统一接口
- Agent 运行时：#[siumai::tool] 宏、RunBudget/StopWhen、生命周期回调、工具修复策略
- 中间件层与跨提供商有序 failover，offline mock（siumai::testing）无需凭据测试
- Axum 服务端协议投影（server-ui/server-openai/server-anthropic/server-gemini）与 MCP stdio/HTTP 会话

## 适用场景

- 在 Rust 应用中用一套 API 接入多家 LLM 提供商并跨提供商 failover
- 构建带工具调用、结构化输出与预算控制的 agent
- 为聊天前端提供兼容 Vercel AI SDK / OpenAI / Anthropic 协议的 SSE 流服务
- 离线 mock 测试 agent 逻辑，不依赖网络与凭据

## 场景标签

`模型网关` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Siumai is a provider-faithful AI SDK and agent runtime for Rust. Generate and stream text, build
> L50: |Language|`generate_text`, `stream_text`, `generate_object`, `stream_object`|`openai`, `anthropic`, `google` / `gem
> L167: |`runtime`, `json-schema`, `macros`|Unified `RunEngine`, `Agent<T>`, `Conversation`, local JSON Schema validation,

## 星数曲线

```mermaid
xychart-beta
    title "YumchaLabs/siumai 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-26 29 → 2026-12-27 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `84bdeb7248a9` · [字段定义](../../DATASET.md)*
