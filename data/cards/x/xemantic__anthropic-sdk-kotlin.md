# xemantic/anthropic-sdk-kotlin

⭐ 67 · Kotlin · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/xemantic/anthropic-sdk-kotlin) · 个人维护

**非官方 Kotlin 多平台 Anthropic SDK：用 Kotlin 开发 Claude 应用**

面向 Kotlin 开发者的非官方 Anthropic SDK，Kotlin 多平台实现，可在 Android、JVM、JavaScript、macOS、iOS、WebAssembly 等环境运行。提供 Messages API 调用、流式响应、从类定义自动生成工具 JSON schema 的 tool use 支持、用量成本计算，以及可自定义 ktor HttpClient（引擎、超时、网关路由、代理与自托管网关的 baseUrl 覆盖）。通过 Gradle 依赖引入，内置重试与 API key 日志脱敏。README 注明处于早期开发阶段，API 仍可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Kotlin 多平台：Android/JVM/JS/iOS/WebAssembly 等目标
- 从 Kotlin 类定义自动提取工具 JSON schema，减少 agent 样板代码
- 流式响应与用量成本计算（costOf/pricedBy）
- 可自定义 ktor HttpClient，支持代理、自托管网关与自定义重试策略

## 适用场景

- 用 Kotlin/Android 开发接入 Claude API 的应用
- 构建带工具调用的 Kotlin AI agent
- 通过自托管网关或代理路由 Anthropic API 请求

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L37: This library is a Kotlin multiplatform
> L134: If you want to write AI agents, you need tools, and this is where this library shines, while removing any boilerpl
> L44: > This SDK is in the early stage of development, so still a subject to API changes,

## 星数曲线

```mermaid
xychart-beta
    title "xemantic/anthropic-sdk-kotlin 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-12-11"]
    y-axis "stars" 65 --> 68
    line [66, 67, 67]
```

2026-11-12 66 → 2026-12-11 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `6a2e345263f7` · [字段定义](../../DATASET.md)*
