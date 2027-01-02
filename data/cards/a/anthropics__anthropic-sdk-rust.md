# anthropics/anthropic-sdk-rust

⭐ 265 · Rust · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/anthropics/anthropic-sdk-rust) · [官网](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust) · 组织维护

**Anthropic 官方 Rust SDK：在 Rust 应用中调用 Claude API**

Anthropic 官方维护的 Rust 客户端库，让 Rust 应用接入 Claude API。自 0.1.0 起由 Anthropic 接管此前社区版（0.0.x，已归档），API 与旧版不同。当前为公开 beta 预发布软件，采用 Apache 2.0 许可，开发中可能出现破坏性变更。通过 crates.io 分发，cargo add 即可安装；要求 Rust 1.94.1+、C 编译器（默认 TLS 库）与 tokio 运行时（默认 HTTP 客户端）。文档位于 docs.rs 与 platform.claude.com，鼓励用户提交 issue 反馈。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Anthropic 官方维护的 Claude API Rust 客户端库
- 通过 crates.io 分发，cargo add anthropic 一行安装
- Apache 2.0 许可，公开 beta 阶段

## 适用场景

- 在 Rust 应用中集成 Claude API 调用
- 为 Rust 服务接入 Anthropic 消息 API
- 需要官方维护与文档支持的 Rust SDK

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L7: > As of version 0.1.0, the `anthropic` crate is developed and maintained by Anthropic, with a different API from 0.0
> L16: The Anthropic SDK for Rust provides access to the Claude API from Rust applications.

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-rust 星数(近 13 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 136 --> 276
    line [147, 186, 217, 227, 238, 241, 243, 246, 248, 251, 263, 265, 265]
```

2026-12-18 147 → 2027-01-02 265（+118）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `bd20775104ca` · [字段定义](../../DATASET.md)*
