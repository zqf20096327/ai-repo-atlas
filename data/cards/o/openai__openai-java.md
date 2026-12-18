# openai/openai-java

⭐ 1,581 · Kotlin · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中调用 OpenAI REST API**

OpenAI 官方发布的 Java 库，为 Java 应用提供对 OpenAI REST API 的访问，发布于 Maven Central。支持 Gradle/Maven 引入，提供仅覆盖 Responses API 的独立构件，以及可选的 Amazon Bedrock 构件用于以 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API。支持系统属性/环境变量配置客户端、云环境工作负载身份认证（K8s/Azure/GCP）、同步与异步客户端、SSE 流式响应、会话历史归一化及 JSON schema 结构化输出。要求 Java 8 或更高。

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

- 官方 Java SDK，经 Maven Central 与 Gradle 分发，需 Java 8+
- 可选 openai-java-bedrock 构件以 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API
- 工作负载身份认证：Kubernetes 服务账户、Azure Managed Identity、GCP ID token、X.509 证书
- 流式响应、ResponseAccumulator 流累加与 JSON schema 结构化输出

## 适用场景

- 在 Java 后端服务中接入 OpenAI API 生成文本
- 在 AWS Bedrock 上以 AWS 凭证调用 OpenAI 兼容模型
- 需要结构化 JSON 输出的 Java 应用
- 云环境（K8s/Azure/GCP）中用短期令牌替代长期 API key 认证

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L68: Use the optional `openai-java-bedrock` artifact to call OpenAI-compatible APIs on Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 1568 --> 1582
    line [1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1581]
```

2026-11-19 1,569 → 2026-12-18 1,581（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `3967c41cf0fb` · [字段定义](../../DATASET.md)*
