# JetBrains/koog

⭐ 4,698 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/JetBrains/koog) · [官网](https://docs.koog.ai) · 组织维护

**JVM/Kotlin 多平台 AI agent 构建框架**

Koog 是 JetBrains 开源的 Kotlin 框架，用于以惯用 Kotlin/Java API 构建并运行 AI agent，覆盖 JVM、JS、WasmJS、Android、iOS 目标。核心机制包括：工具调用、图式工作流、状态持久化与重试、会话历史压缩、运行中切换 LLM 提供商、MCP/ACP 协议集成、基于向量嵌入的 RAG 记忆、流式 API 与 OpenTelemetry 可观测性。通过 Gradle/Maven 依赖引入，JVM 需 JDK 17+，遵循语义化版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 多平台部署：JVM/JS/WasmJS/Android/iOS
- Agent 持久化与内置重试的容错机制
- 不丢失历史的运行时 LLM 切换
- MCP 与 ACP 协议集成、可组合的模块化特性系统

## 适用场景

- 在 Spring Boot/Ktor 应用中嵌入 AI agent
- 构建跨后端与移动端的多平台 agent
- 用图式工作流编排复杂的多工具 agent 行为
- 对 agent 执行做追踪与可观测性监控

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Koog is a Kotlin-based framework designed to build and run AI agents entirely in idiomatic Kotlin and Java API. It 
> L31: - **Multiplatform development**: Deploy agents across JVM, JS, WasmJS, Android, and iOS targets using Kotlin Multip
> L34: - **Enterprise-ready integrations**: Utilize integration with popular JVM frameworks such as Spring Boot and Ktor t

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/koog 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4665 --> 4701
    line [4668, 4671, 4674, 4675, 4676, 4678, 4677, 4678, 4680, 4682, 4683, 4686, 4692, 4691, 4690, 4688, 4690, 4689, 4690, 4691, 4692, 4693, 4696, 4698]
```

2026-11-24 4,668 → 2026-12-23 4,698（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `95640f84546f` · [字段定义](../../DATASET.md)*
