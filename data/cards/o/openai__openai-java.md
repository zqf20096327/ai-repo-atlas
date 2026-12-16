# openai/openai-java

⭐ 1,581 · Kotlin · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 应用接入 OpenAI REST API 的官方 SDK**

OpenAI 官方 Java SDK，通过 Maven Central 分发，让 Java 应用调用 OpenAI REST API。主要接口为 Responses API，支持同步与异步客户端、SSE/JSONL 流式响应、结构化输出（可从 Java 类派生 JSON schema）、响应历史归一化与流式累加助手。客户端可经系统属性或环境变量配置，并提供 Kubernetes/Azure/GCP 工作负载身份与 X.509 证书认证；另有可选 openai-java-bedrock 构件调用 Amazon Bedrock 上的 OpenAI 兼容 API。SDK 构件要求 Java 8 或更高版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 SDK，经 Maven Central 分发，Gradle/Maven 均可引入
- 支持 Responses API、流式响应与结构化输出（JSON schema）
- 支持 Kubernetes/Azure/GCP 工作负载身份与 X.509 证书认证
- 可选 openai-java-bedrock 构件以 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 后端应用中生成文本或结构化输出
- 以流式方式消费模型响应并逐块处理
- 云环境（K8s/Azure/GCP）下用短期凭证替代长期 API key 认证
- 在 AWS Bedrock 上调用 OpenAI 兼容接口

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `100f2c531468` · [字段定义](../../DATASET.md)*
