# openai/openai-java

⭐ 1,575 · Kotlin · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中调用 OpenAI REST API**

OpenAI 官方发布的 Java SDK，为 Java 应用提供访问 OpenAI REST API 的客户端，主接口为 Responses API。支持 Gradle/Maven 引入，要求 Java 8 以上。提供系统属性与环境变量两种配置方式、同步/异步客户端、SSE/JSONL 流式响应与 ResponseAccumulator 累积辅助、基于 JSON schema 的结构化输出（可从 Java 类推导 schema），以及云环境下的 workload identity 认证（Kubernetes 服务账号、Azure Managed Identity、GCP ID token、X.509 证书交换）。另提供可选 openai-java-bedrock 构件以 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API。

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

- 官方 Java SDK，提供对 OpenAI REST API 的访问，主接口为 Responses API
- 同步与异步客户端、流式响应及 ResponseAccumulator 流累积辅助
- 结构化输出：从 Java 类推导 JSON schema 并反序列化为该类实例
- workload identity 认证：K8s/Azure/GCP 短期令牌与 X.509 证书交换

## 适用场景

- 在 Java 后端服务中集成 OpenAI 模型调用
- 需要流式输出或结构化 JSON 输出的 Java 应用
- 在 Kubernetes/Azure/GCP 云环境中用短期凭证认证调用 OpenAI API
- 通过 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L50: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 15 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 1555 --> 1576
    line [1556, 1565, 1566, 1567, 1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575]
```

2026-11-06 1,556 → 2026-12-06 1,575（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f0dd027aa38c` · [字段定义](../../DATASET.md)*
