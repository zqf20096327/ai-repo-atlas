# JetBrains/koog

⭐ 4,683 · Kotlin · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/JetBrains/koog) · [官网](https://docs.koog.ai) · 组织维护

**面向 JVM/Kotlin 开发者的多平台 AI agent 构建框架**

Koog 是 JetBrains 开源的 Kotlin/Java AI agent 框架，通过类型安全的 DSL 构建可与工具交互、执行图工作流、支持流式响应的 agent。提供故障重试与 agent 状态持久化、会话历史压缩、RAG 记忆、MCP 与 ACP 协议集成，支持 Spring Boot/Ktor 集成与 OpenTelemetry 可观测性导出。目标平台覆盖 JVM、JS、WasmJS、Android 与 iOS，运行需 JDK 17+ 与 Kotlin 2.3.10+，依赖经 Maven Central 以 Gradle 或 Maven 引入，采用 Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多平台部署：JVM/JS/WasmJS/Android/iOS（当前支持 JVM、JS、WasmJS、iOS）
- 内置重试、状态持久化与 LLM 切换时保留会话历史
- MCP 工具与 ACP 协议集成，向量嵌入与 RAG 记忆
- Spring Boot/Ktor 集成与 OpenTelemetry 可观测性（W&B Weave、Langfuse）

## 适用场景

- 在 JVM 后端服务中构建企业级 AI agent 工作流
- 用 Kotlin 开发 Android/iOS 端 AI agent 应用
- 基于 MCP 工具接入外部系统与 API
- 长对话场景下压缩历史并控制 token 消耗

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L25: Koog is a Kotlin-based framework designed to build and run AI agents entirely in idiomatic Kotlin and Java API. It 
> L34: - **Enterprise-ready integrations**: Utilize integration with popular JVM frameworks such as Spring Boot and Ktor t
> L47: ### Available LLM providers and platforms

## 星数曲线

```mermaid
xychart-beta
    title "JetBrains/koog 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 4630 --> 4687
    line [4634, 4654, 4655, 4656, 4657, 4658, 4660, 4662, 4664, 4665, 4666, 4665, 4666, 4668, 4671, 4674, 4675, 4676, 4678, 4677, 4678, 4680, 4682, 4683, 4683]
```

2026-11-07 4,634 → 2026-12-07 4,683（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `33e7d09d6635` · [字段定义](../../DATASET.md)*
