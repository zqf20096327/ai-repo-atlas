# anthropics/anthropic-sdk-rust

⭐ 241 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/anthropic-sdk-rust) · [官网](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust) · 组织维护

**Anthropic 官方 Rust 客户端库，用于调用 Claude API**

Anthropic 官方维护的 Rust SDK（公共 beta，Apache 2.0 许可），使 Rust 应用程序能够访问 Claude API。0.1.0 起由 Anthropic 接管此前社区版（0.0.9 及以下）并更换了 API。通过 cargo add 安装，文档覆盖每个类型、方法与 Cargo feature。要求 Rust 1.94.1+，默认 TLS 库需 C 编译器，默认 HTTP 客户端基于 tokio 运行时。仍处预发布阶段，后续可能出现破坏性变更。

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

- Anthropic 官方开发与维护的 Claude API Rust 客户端
- 通过 crates.io 以 cargo add anthropic 安装
- 文档完整覆盖类型、方法与 Cargo feature
- Apache 2.0 许可，处于公共 beta 阶段

## 适用场景

- 在 Rust 应用中接入 Claude API
- 从社区版 0.0.x SDK 迁移到官方 SDK
- 查阅 Rust 调用 Claude API 的类型与方法参考

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L16: The Anthropic SDK for Rust provides access to the Claude API from Rust applications.
> L7: > As of version 0.1.0, the `anthropic` crate is developed and maintained by Anthropic, with a different API from 0.0

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-rust 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 138 --> 250
    line [147, 186, 217, 227, 238, 241]
```

2026-12-18 147 → 2026-12-23 241（+94）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `9574f98c514a` · [字段定义](../../DATASET.md)*
