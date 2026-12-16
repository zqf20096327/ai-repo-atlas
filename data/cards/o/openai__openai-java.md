# openai/openai-java

⭐ 1,581 · Kotlin · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中调用 OpenAI REST API**

OpenAI 官方发布的 Java 库，提供对 OpenAI REST API 的便捷访问。以 Gradle/Maven 依赖形式发布到 Maven Central，要求 Java 8 及以上。支持 Responses API 生成文本、SSE/JSONL 流式响应、结构化输出（JSON Schema 映射到 Java 类）、同步/异步客户端、Responses 历史归一化，以及通过系统属性或环境变量配置 API key、baseUrl 等选项。另提供可选的 openai-java-bedrock 模块，可用 AWS 凭证调用 Amazon Bedrock 上的 OpenAI 兼容 API；支持工作负载身份认证（Kubernetes、Azure、GCP）。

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

- 提供 Responses API 文本生成与 SSE/JSONL 流式响应（含 ResponseAccumulator 累积助手）
- 结构化输出：从 Java 类派生 JSON Schema 并反序列化为类型实例
- 支持同步与异步客户端、系统属性/环境变量双通道配置
- 可选 Bedrock 模块以 AWS 凭证签名调用，支持 K8s/Azure/GCP 工作负载身份认证

## 适用场景

- 在 Java 后端应用中接入 OpenAI 模型生成文本
- 用 Java 类定义 JSON Schema 获取结构化模型输出
- 在 Kubernetes/Azure/GCP 云环境中用短期令牌认证调用 API
- 通过 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L68: Use the optional `openai-java-bedrock` artifact to call OpenAI-compatible APIs on Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 16 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1564 --> 1582
    line [1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1581]
```

2026-11-17 1,565 → 2026-12-16 1,581（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b95982842071` · [字段定义](../../DATASET.md)*
