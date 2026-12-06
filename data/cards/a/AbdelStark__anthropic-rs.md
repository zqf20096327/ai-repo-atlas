# AbdelStark/anthropic-rs

⭐ 83 · Rust · MIT · 推送 2026-12-03 · [GitHub](https://github.com/AbdelStark/anthropic-rs) · [官网](https://docs.rs/anthropic) · 个人维护

**Anthropic Messages API 的 Rust 异步 SDK：供 Rust 开发者接入**

面向 Rust 开发者的 Anthropic Messages API 类型化异步客户端，基于 Tokio 与 Reqwest 实现。提供类型化消息构建器、SSE 流式事件处理（StreamAccumulator）、tool-use 完整循环辅助函数、prompt caching、extended thinking、图片/文档块、count_tokens、模型列表与 Message Batches 接口，并支持重试策略配置。README 声明该仓库已归档，crate 名称移交 Anthropic，0.0.9 为本仓库最终版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化异步客户端，SSE 流式事件折叠为完整响应
- run_tool_loop 辅助完整 tool-use 调用-执行-回复循环
- 支持 prompt caching、extended thinking、图片/文档块与 Message Batches
- 可配置重试策略与 rustls/native-tls 切换

## 适用场景

- 在 Rust 应用中接入 Claude Messages API
- 构建需要流式输出与工具调用的 Rust 应用
- 通过 Message Batches 做批量消息处理

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: > **⚠️ Deprecated, name transferred to Anthropic.** This was an unofficial, community-built Rust SDK for the Anthrop
> L5: Typed async Rust client for Anthropic's Messages API with structured requests, SSE streaming, and tool-use payloads.
> L5: Typed async Rust client for Anthropic's Messages API with structured requests, SSE streaming, and tool-use payloads.

## 星数曲线

```mermaid
xychart-beta
    title "AbdelStark/anthropic-rs 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-13", "2026-12-06"]
    y-axis "stars" 80 --> 84
    line [81, 82, 83, 83]
```

2026-11-06 81 → 2026-12-06 83（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8e32921c6ce3` · [字段定义](../../DATASET.md)*
