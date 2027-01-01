# YumchaLabs/siumai

⭐ 29 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/YumchaLabs/siumai) · [官网](https://docs.rs/siumai) · 组织维护

**Rust 开发者的多 LLM 提供商统一类型安全 SDK 与 Agent 运行时**

面向 Rust 开发者的 provider-faithful AI SDK：提供 Language、Embedding、Image、Speech、Transcription、Rerank、Video 等 8 个可移植模型族契约，统一覆盖托管提供商、本地推理服务器与离线测试。关键机制包括统一 RunEngine 驱动的 Agent<T>（带 RunBudget/StopWhen/生命周期回调）、#[siumai::tool] 宏生成可测试工具、结构化输出修复、跨提供商 failover、中间件层、离线 mock 测试、Axum 服务端协议投影与 MCP 会话集成。需 Rust 1.95+，通过 cargo/Cargo.toml 引入。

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

- 8 个可移植模型族契约覆盖文本/嵌入/图像/语音/转录/重排/视频
- Agent<T> 统一执行引擎：RunBudget 限额、StopWhen 谓词、全生命周期回调
- #[siumai::tool] 宏：Rust 函数直接可调用、可单元测试，支持可恢复/致命工具错误
- 离线 mock 测试（MockLanguageModel 等）无需网络与凭据

## 适用场景

- 在 Rust 应用中以单一 API 接入多家 LLM 提供商并按需切换
- 构建带工具调用、预算限制与结构化输出的 Agent
- 用离线 mock 在无凭据环境下测试 LLM 逻辑
- 通过 Axum 服务端投影向 Vercel AI SDK/OpenAI/Anthropic/Gemini 客户端提供流式接口

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Siumai is a provider-faithful AI SDK and agent runtime for Rust. Generate and stream text, build
> L6: `Video`) power hosted providers, local inference servers, and offline tests.
> L70: One unified execution engine powers `Agent<T>`, `generate_text`, `stream_text`, `generate_object`,

## 星数曲线

```mermaid
xychart-beta
    title "YumchaLabs/siumai 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-01"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-26 29 → 2027-01-01 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `24fc92c4e66b` · [字段定义](../../DATASET.md)*
