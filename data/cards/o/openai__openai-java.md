# openai/openai-java

⭐ 1,574 · Kotlin · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 应用访问 OpenAI REST API 的官方 SDK**

OpenAI 官方提供的 Java SDK，通过 Maven Central 发布，供 Java 应用调用 OpenAI REST API。以 Responses API 为主要接口，支持文本生成、流式响应、结构化输出（JSON schema 到 Java 类的映射）、同步与异步客户端、本地会话历史管理等。客户端可经系统属性或环境变量配置，支持 Kubernetes/Azure/GCP 的工作负载身份认证与 X.509 证书交换。SDK 构件需 Java 8 或更高版本；另提供仅含 Responses API 的独立构件和可选的 Amazon Bedrock 构件。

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

- 提供 Maven/Gradle 依赖安装，发布于 Maven Central
- 支持流式响应（SSE/JSONL）与异步客户端
- 结构化输出可将 JSON schema 映射为 Java 类实例
- 支持工作负载身份认证（Kubernetes/Azure/GCP）与 X.509 证书

## 适用场景

- 在 Java 后端应用中集成 OpenAI 模型生成文本
- 在云环境（K8s/Azure/GCP）中用短期凭证替代长期 API key 调用 OpenAI
- 需要结构化 JSON 输出并直接反序列化为 Java 类的场景
- 在 Amazon Bedrock 上调用 OpenAI 兼容 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 16 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1555 --> 1576
    line [1556, 1565, 1566, 1567, 1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574]
```

2026-11-07 1,556 → 2026-12-07 1,574（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `06b04c3f8298` · [字段定义](../../DATASET.md)*
