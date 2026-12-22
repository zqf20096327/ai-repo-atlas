# openai/openai-java

⭐ 1,583 · Kotlin · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 应用访问 OpenAI API 的官方 SDK**

OpenAI 官方 Java SDK，通过 Maven Central 发布，供 Java 应用访问 OpenAI REST API。提供同步与异步客户端、流式响应处理、结构化输出（JSON schema 映射到 Java 类）、响应历史归一化等能力；支持系统属性/环境变量配置，支持 Kubernetes、Azure、GCP 的工作负载身份认证与 X.509 证书认证；另有可选 artifact 用于调用 Amazon Bedrock 上的 OpenAI 兼容 API。框架中立 artifact 需 Java 8 或更高版本。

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

- 同步与异步客户端，支持 SSE/JSONL 流式响应与 ResponseAccumulator 累积
- 结构化输出：从 Java 类派生 JSON schema 并反序列化响应
- 支持 Kubernetes/Azure/GCP 工作负载身份认证与 X.509 客户端证书认证
- 可选 openai-java-bedrock artifact 调用 Amazon Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 后端服务中集成 OpenAI 文本生成能力
- 需要流式输出或结构化 JSON 输出的 LLM 应用开发
- 云环境（K8s/Azure/GCP）下用短令牌替代长期 API key 认证

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L68: Use the optional `openai-java-bedrock` artifact to call OpenAI-compatible APIs on Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 16 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 1568 --> 1584
    line [1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1582, 1583, 1583]
```

2026-11-23 1,569 → 2026-12-22 1,583（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8e706ae4b244` · [字段定义](../../DATASET.md)*
