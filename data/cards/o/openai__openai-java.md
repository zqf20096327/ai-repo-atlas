# openai/openai-java

⭐ 1,589 · Kotlin · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI API 的官方 Java SDK，供 Java 应用接入调用**

OpenAI 官方发布的 Java 库，通过 REST API 访问 OpenAI 服务。经 Gradle 或 Maven 依赖引入，要求 Java 8 及以上。主要交互接口为 Responses API，支持文本生成、SSE/JSONL 流式响应、ResponseAccumulator 流累积、JSON schema 结构化输出（可从 Java 类自动派生 schema）、同步与异步客户端、会话历史规范化。客户端支持系统属性与环境变量配置（apiKey/orgId/baseUrl 等），提供 Kubernetes、Azure、GCP 的工作负载身份短令牌认证与 X.509 证书交换，另有可选 artifact 接入 Amazon Bedrock 上的 OpenAI 兼容 API。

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

- 提供 Responses API 客户端，支持流式与非流式文本生成
- 支持从 Java 类派生 JSON schema 的结构化输出
- 支持 Kubernetes/Azure/GCP 工作负载身份与 X.509 证书认证
- 可选 openai-java-bedrock artifact 调用 Amazon Bedrock 上的 OpenAI 兼容 API

## 适用场景

- 在 Java 应用中调用 OpenAI 模型生成文本
- 对模型输出按 JSON schema 做结构化解析
- 在云环境（K8s/Azure/GCP）用短期令牌而非长期 API key 认证
- 通过 AWS 凭证调用 Bedrock 上的 OpenAI 兼容模型

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 1569 --> 1590
    line [1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1581, 1582, 1583, 1585, 1587, 1588, 1589, 1589]
```

2026-11-28 1,573 → 2026-12-27 1,589（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `806e7136138b` · [字段定义](../../DATASET.md)*
