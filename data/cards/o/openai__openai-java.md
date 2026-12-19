# openai/openai-java

⭐ 1,581 · Kotlin · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中接入 OpenAI REST API**

OpenAI 官方发布的 Java 库，通过 Maven Central 分发，提供对 OpenAI REST API 的访问。以 Responses API 为主要接口，支持同步/异步客户端、SSE 流式响应及累积助手、结构化输出（从 Java 类派生 JSON Schema）、工作负载身份认证（Kubernetes/Azure/GCP/X.509 证书换取短期令牌）、系统属性与环境变量配置。提供可选的 openai-java-bedrock artifact 用于经 AWS 凭证调用 Amazon Bedrock 上的 OpenAI 兼容 API。要求 Java 8 或更高。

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

- 同步与异步客户端，支持 SSE/JSONL 流式响应与 ResponseAccumulator 累积
- 结构化输出：从 Java 类派生 JSON Schema 并反序列化为实例
- 工作负载身份认证：K8s 服务账户、Azure Managed Identity、GCP ID token、X.509 证书
- 可选 openai-java-bedrock artifact，用 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 后端应用中调用 OpenAI 模型生成文本
- 在 Kubernetes/Azure/GCP 云环境中用短期令牌替代长期 API key 认证
- 需要流式输出与结构化 JSON 响应的 Java 应用
- 通过 AWS 凭证调用 Amazon Bedrock 上的 OpenAI 兼容接口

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
    x-axis ["2026-11-20", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19"]
    y-axis "stars" 1568 --> 1582
    line [1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1581]
```

2026-11-20 1,569 → 2026-12-19 1,581（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8ea6cf57caf4` · [字段定义](../../DATASET.md)*
