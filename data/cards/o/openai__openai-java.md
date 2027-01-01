# openai/openai-java

⭐ 1,590 · Kotlin · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 应用访问 OpenAI REST API 的官方 SDK**

OpenAI 官方发布的 Java 库，封装对 OpenAI REST API 的访问：提供同步与异步客户端、SSE 流式响应处理、结构化输出（JSON schema 映射到 Java 类）、Responses 历史归一化与响应事件累积器。客户端支持系统属性/环境变量/手动配置，含云环境 workload identity 认证（X.509、Kubernetes 服务账号、Azure Managed Identity、GCP ID token）。通过 Gradle/Maven 从 Maven Central 引入，需 Java 8+。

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

- 同步与异步客户端，流式响应通过 StreamResponse/AsyncStreamResponse 处理
- 结构化输出：由 Java 类自动派生 JSON schema 并反序列化响应
- workload identity 认证：X.509 证书、K8s 服务账号、Azure/GCP 短期令牌
- 可选 openai-java-bedrock 工件调用 Amazon Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 后端应用中调用 OpenAI 模型生成文本
- 对模型响应做流式处理并累积为完整 Response
- 用 JSON schema 保证模型输出符合自定义 Java 类结构
- 在云环境（K8s/Azure/GCP）用短期令牌认证访问 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1568 --> 1592
    line [1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1582, 1583, 1585, 1587, 1588, 1589, 1590, 1590]
```

2026-12-02 1,571 → 2027-01-01 1,590（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `202ea307e33b` · [字段定义](../../DATASET.md)*
