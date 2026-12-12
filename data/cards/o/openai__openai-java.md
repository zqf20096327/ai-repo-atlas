# openai/openai-java

⭐ 1,579 · Kotlin · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 开发者接入 OpenAI REST API 的官方 SDK**

OpenAI 官方 Java SDK，从 Java 应用访问 OpenAI REST API。通过 Gradle/Maven 安装，提供同步与异步客户端、流式响应处理、结构化输出（JSON Schema 映射到 Java 类）、Responses 历史归一化等能力。客户端支持系统属性/环境变量/手动三种配置方式，并提供云环境工作负载身份认证（Kubernetes/Azure/GCP/X.509 证书）。另有可选 openai-java-bedrock 模块调用 Amazon Bedrock 上的 OpenAI 兼容 API。要求 Java 8 或更高版本。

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

- 同步/异步客户端与 SSE/JSONL 流式响应处理（StreamResponse、ResponseAccumulator）
- 结构化输出：从 Java 类派生 JSON Schema 并反序列化响应
- 云环境工作负载身份认证（K8s 服务账号、Azure Managed Identity、GCP、X.509）
- 可选 Bedrock 模块，以 AWS 凭证签名调用 OpenAI 兼容 API

## 适用场景

- 在 Java 后端服务中调用 OpenAI 模型生成文本
- 在 Kubernetes/Azure/GCP 云环境中用短时令牌替代长期 API key 认证
- 需要流式输出或结构化 JSON 响应的 Java 应用
- 通过 AWS 凭证调用 Amazon Bedrock 上的 OpenAI 兼容接口

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 1564 --> 1580
    line [1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579]
```

2026-11-13 1,565 → 2026-12-12 1,579（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `e6f75f3f9809` · [字段定义](../../DATASET.md)*
