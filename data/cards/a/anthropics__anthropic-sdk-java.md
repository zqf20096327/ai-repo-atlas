# anthropics/anthropic-sdk-java

⭐ 402 · Kotlin · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/anthropics/anthropic-sdk-java) · 组织维护

**在 Java 应用中接入 Claude API 的官方 SDK**

Anthropic 官方发布的 Java 语言 SDK，通过 Maven Central 分发，使 Java 应用能够访问 Claude API。提供 AnthropicClient 与基于 OkHttp 的客户端实现，以及 messages 等模型类。文档位于 platform.claude.com。要求 Java 8 及以上；许可证由 MIT 变更为 Apache License 2.0，此前发布的版本与合并的历史贡献仍遵循 MIT。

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

- 通过 Maven Central 分发，支持 Gradle 与 Maven 两种依赖引入方式
- 提供同步 OkHttp 客户端与 messages 消息模型类
- 要求 Java 8+
- 许可证为 Apache License 2.0，历史版本保留 MIT

## 适用场景

- 在 Java 后端服务中调用 Claude API 生成对话消息
- 为现有 Java 应用集成 Claude 能力
- 需要 Maven/Gradle 依赖管理的团队接入 Claude

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L5: The Anthropic SDK for Java provides access to the Claude API from Java applications.
> L32: import com.anthropic.client.AnthropicClient;

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/anthropic-sdk-java 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 390 --> 403
    line [393, 392, 393, 391, 392, 394, 396, 397, 396, 398, 399, 400, 401, 402, 402]
```

2026-11-24 393 → 2026-12-23 402（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `d900f64982ff` · [字段定义](../../DATASET.md)*
