# anthropics/anthropic-sdk-java

⭐ 402 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/anthropics/anthropic-sdk-java) · 组织维护

**Java 应用接入 Claude API 的官方 SDK**

Anthropic 官方 Java SDK，从 Java 应用调用 Claude API。通过 Maven Central 发布，支持 Gradle 与 Maven 两种依赖引入方式；内置基于 OkHttp 的同步客户端 AnthropicOkHttpClient，使用 messages 包下的模型类处理消息结构。要求 Java 8+。文档位于 platform.claude.com。许可证由 MIT 变更为 Apache 2.0，早期版本及变更前合并的第三方贡献仍按 MIT 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供访问 Claude API 的 Java 客户端（基于 OkHttp）
- 支持 Gradle 与 Maven 依赖引入，发布于 Maven Central
- 要求 Java 8+

## 适用场景

- 在 Java 后端服务中调用 Claude API
- 在 Java 应用中构建消息对话功能

## 场景标签

 · 领域:AI 生态/SDK

## 证据(README 行号)

> L5: The Anthropic SDK for Java provides access to the Claude API from Java applications.
> L16: implementation("com.anthropic:anthropic-java:3.25.0")

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-java 星数(近 14 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 390 --> 403
    line [393, 392, 393, 391, 392, 394, 396, 397, 396, 398, 399, 400, 401, 402]
```

2026-11-23 393 → 2026-12-22 402（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b9dee448e3d0` · [字段定义](../../DATASET.md)*
