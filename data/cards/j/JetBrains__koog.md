# JetBrains/koog

⭐ 4,695 · Kotlin · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/JetBrains/koog) · [官网](https://docs.koog.ai) · 组织维护

**为 JVM/多平台开发者提供构建 AI Agent 的 Kotlin 框架**

JetBrains 开源的 Kotlin 框架，用于以纯 Kotlin/Java API 构建并运行 AI Agent，支持工具调用、复杂工作流与用户交互。基于 Kotlin Multiplatform，可部署到 JVM、JS、WasmJS、Android 与 iOS。内置重试与状态持久化容错、历史压缩、RAG 与记忆、流式 API、图式工作流、MCP/ACP 集成、OpenTelemetry 可观测性（W&B Weave、Langfuse），并支持多 LLM 间切换且保留对话历史。经 Maven Central 以 Gradle/Maven 依赖引入，要求 JDK 17+ 与 Kotlin 2.3.10+，Apache 2.0 许可。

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

- Kotlin Multiplatform 覆盖 JVM/JS/WasmJS/Android/iOS 部署
- 内置重试、状态持久化与 LLM 切换的容错机制
- MCP 与 Agent Client Protocol 集成、向量嵌入 RAG 记忆
- Spring Boot/Ktor 集成与 OpenTelemetry 可观测性导出

## 适用场景

- 用 Kotlin/Java 在后端服务中构建企业级 AI Agent
- 开发能运行在 Android/iOS 上的跨平台智能体应用
- 需要在多 LLM 提供商间切换并保留会话历史的场景

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Koog is a Kotlin-based framework designed to build and run AI agents entirely in idiomatic Kotlin and Java API. It 
> L31: - **Multiplatform development**: Deploy agents across JVM, JS, WasmJS, Android, and iOS targets using Kotlin Multip
> L34: - **Enterprise-ready integrations**: Utilize integration with popular JVM frameworks such as Spring Boot and Ktor t

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/koog 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4676 --> 4701
    line [4678, 4680, 4682, 4683, 4686, 4692, 4691, 4690, 4688, 4690, 4689, 4690, 4691, 4692, 4693, 4696, 4698, 4699, 4697, 4698, 4699, 4697, 4696, 4695, 4695]
```

2026-12-03 4,678 → 2027-01-01 4,695（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8e6176d8ee13` · [字段定义](../../DATASET.md)*
