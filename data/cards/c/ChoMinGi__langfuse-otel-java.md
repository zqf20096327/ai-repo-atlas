# ChoMinGi/langfuse-otel-java

⭐ 11 · Java · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ChoMinGi/langfuse-otel-java) · [官网](https://chomingi.github.io/langfuse-otel-java/) · 个人维护

**Java/Spring AI/LangChain4j 应用接入 Langfuse 链路追踪**

基于 OpenTelemetry 的 Java 追踪库，将工具与模型调用记录为 Langfuse 中的链路。提供三种接入方式：Spring Boot starter 对受支持的模型 bean 自动埋点、Java core 手动包裹 observation、外部模式复用已有 OpenTelemetry SDK。记录模型名、token 用量、模型参数与流式首 token 时间；输入输出与异常信息默认关闭，需显式开启内容捕获。当前版本 0.2.3 为 production preview，不支持 Spring AOT 与 GraalVM native-image。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Spring Boot starter 对 Spring AI 与 LangChain4j 模型调用自动埋点（chat、流式、embeddings、图像）
- Java core 提供显式 observation API，支持异步、显式父级与取消
- 支持内容与异常脱敏（redactor），输入输出默认不采集
- 外部模式可复用应用已有的 OpenTelemetry SDK 与 Collector

## 适用场景

- 为 Spring Boot 中的 Spring AI/LangChain4j 调用接入 Langfuse 追踪
- 在一条链路中同时查看工具调用与模型调用及 token 用量
- 自托管 Langfuse（v3.22.0+）的 Java 应用接入 OTLP 导出

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Trace Java AI applications in Langfuse with OpenTelemetry.** Follow tool and model calls in one
> L15: |Spring AI or LangChain4j in Spring Boot|Spring Boot starter for automatic tracing of supported model beans|

## 星数曲线

```mermaid
xychart-beta
    title "ChoMinGi/langfuse-otel-java 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-22"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-22 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2614e5c3ec62` · [字段定义](../../DATASET.md)*
