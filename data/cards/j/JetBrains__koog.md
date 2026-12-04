# JetBrains/koog

⭐ 4,680 · Kotlin · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/JetBrains/koog) · [官网](https://docs.koog.ai) · 组织维护

**给 JVM/多平台开发者用的 Kotlin AI agent 构建框架**

Koog 是 JetBrains 开发的 Kotlin/Java 框架，用于构建并运行 AI agent，可部署到 JVM、JS、WasmJS、Android 与 iOS 目标平台。核心机制包括：工具调用与图式工作流、agent 状态持久化与失败重试、长对话历史压缩以优化 token 用量、运行中切换 LLM 并保留对话历史、MCP 与 ACP 协议集成、基于向量嵌入与 RAG 的知识检索记忆，以及 OpenTelemetry 导出（W&B Weave、Langfuse）做监控调试。要求 JDK 17+ 与 Kotlin 2.3.10+，通过 Gradle/Maven 从 Maven Central 引入依赖使用，采用 Apache 2.0 许可并遵循语义化版本。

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

- 多平台部署：JVM、JS、WasmJS、Android、iOS 目标
- agent 持久化与内置重试的容错机制
- LLM 运行中切换且保留历史，可在多个 provider 间重路由
- MCP 与 Agent Client Protocol 集成、OpenTelemetry 可观测性导出

## 适用场景

- 用 Spring Boot/Ktor 给 JVM 应用嵌入 AI agent
- 在 Android/iOS 上运行跨平台 Kotlin agent
- 构建需要状态恢复与重试的长时运行 agent 工作流

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Koog is a Kotlin-based framework designed to build and run AI agents entirely in idiomatic Kotlin and Java API. It 
> L31: - **Multiplatform development**: Deploy agents across JVM, JS, WasmJS, Android, and iOS targets using Kotlin Multip

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/koog 星数(近 24 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4630 --> 4684
    line [4647, 4649, 4634, 4654, 4655, 4656, 4657, 4658, 4660, 4662, 4664, 4665, 4666, 4665, 4666, 4668, 4671, 4674, 4675, 4676, 4678, 4677, 4678, 4680]
```

2026-11-01 4,647 → 2026-12-04 4,680（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `fc068d58e845` · [字段定义](../../DATASET.md)*
