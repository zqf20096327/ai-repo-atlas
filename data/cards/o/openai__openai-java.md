# openai/openai-java

⭐ 1,573 · Kotlin · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方发布的 Java SDK，从 Java 应用访问 OpenAI REST API，发布于 Maven Central。主要 API 为 Responses API，同时长期支持 Chat Completions；支持同步/异步客户端、SSE/JSONL 流式响应、流式累积助手、JSON Schema 结构化输出。客户端可经系统属性或环境变量配置，并提供云端工作负载身份认证（Kubernetes、Azure、GCP）与 X.509 证书交换令牌。可选 openai-java-bedrock artifact 调用 Amazon Bedrock 上的 OpenAI 兼容 API。SDK 构件需 Java 8 或更高版本。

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

- 官方 Java SDK，通过 Maven/Gradle 依赖接入 OpenAI REST API
- 支持同步与异步客户端、SSE 流式响应与 ChatCompletionAccumulator 累积
- 支持 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 证书令牌交换
- 可选 openai-java-bedrock artifact 经 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 后端服务中调用 OpenAI 模型生成文本
- 构建需要流式输出的对话/生成应用
- 在 Kubernetes/Azure/GCP 云环境中用短期令牌认证替代长期 API key
- 通过 AWS 凭证访问 Amazon Bedrock 上的 OpenAI 兼容 API

## 场景标签

 · 领域:AI 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L50: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L68: ## Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1555 --> 1574
    line [1559, 1556, 1565, 1566, 1567, 1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573]
```

2026-11-01 1,559 → 2026-12-04 1,573（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `180421d8520a` · [字段定义](../../DATASET.md)*
