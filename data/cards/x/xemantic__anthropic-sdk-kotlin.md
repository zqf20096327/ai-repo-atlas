# xemantic/anthropic-sdk-kotlin

⭐ 67 · Kotlin · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/xemantic/anthropic-sdk-kotlin) · 个人维护

**Anthropic API 的非官方 Kotlin 多平台 SDK**

面向 Kotlin 开发者的非官方 Anthropic SDK，Kotlin multiplatform 实现，同一套代理代码可运行于 Android、JVM、JavaScript、macOS、iOS、WebAssembly 等环境。基于 ktor HttpClient，提供消息请求 DSL、流式响应、工具定义（从类定义自动提取 JSON schema）、成本计算，支持自定义 HTTP 客户端、网关与代理场景下的 baseUrl 覆盖与自定义 Authorization 头。通过 Maven Central 分发，处于早期阶段，API 仍可能变动。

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

- Kotlin multiplatform：覆盖 Android/JVM/JS/macOS/iOS/WebAssembly 等目标
- 工具调用：从 data class 自动提取 JSON schema，减少样板代码
- 流式响应与请求 DSL，支持成本计算聚合
- 可定制 ktor HttpClient：网关路由、代理、重试与日志配置

## 适用场景

- 用 Kotlin 编写调用 Claude API 的 AI agent
- 一套代码在 Android、iOS、JVM 等多平台复用 agent 逻辑
- 需要通过自托管网关或代理访问 Anthropic API

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L37: This library is a Kotlin multiplatform
> L44: > This SDK is in the early stage of development, so still a subject to API changes,

## 星数曲线

```mermaid
xychart-beta
    title "xemantic/anthropic-sdk-kotlin 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 66 --> 68
    line [67, 67]
```

2026-11-22 67 → 2026-12-21 67（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4f3d8b150c05` · [字段定义](../../DATASET.md)*
