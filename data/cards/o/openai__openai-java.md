# openai/openai-java

⭐ 1,587 · Kotlin · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**Java 应用接入 OpenAI REST API 的官方 SDK**

OpenAI 官方 Java SDK，封装 OpenAI REST API：支持 Responses API 生成文本、SSE/JSONL 流式响应、结构化输出（JSON schema 自动映射到 Java 类）、同步与异步客户端。提供 Gradle/Maven 安装途径及仅 Responses 的精简依赖包；支持环境变量/系统属性/手动配置客户端参数，内置工作负载身份认证（Kubernetes、Azure Managed Identity、GCP ID token、X.509 证书）与可选 Amazon Bedrock artifact。要求 Java 8 或更高。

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

- Responses API 生成文本，含流式与异步客户端
- 结构化输出：从 Java 类派生 JSON schema 并反序列化
- 工作负载身份认证（K8s/Azure/GCP/X.509）
- 可选 openai-java-bedrock artifact 经 AWS 凭证调用 Bedrock

## 适用场景

- 在 Java 服务端应用中调用 OpenAI 模型生成文本
- 需要流式响应或异步处理的对话/生成功能
- 云环境（K8s/Azure/GCP）下用短令牌认证接入 API
- 输出需符合固定 JSON schema 的结构化调用

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1569 --> 1588
    line [1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1582, 1583, 1585, 1587]
```

2026-11-25 1,570 → 2026-12-24 1,587（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `90cac5a4afcc` · [字段定义](../../DATASET.md)*
