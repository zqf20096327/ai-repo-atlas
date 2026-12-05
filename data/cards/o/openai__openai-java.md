# openai/openai-java

⭐ 1,574 · Kotlin · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中访问 OpenAI REST API**

OpenAI 官方发布的 Java 库，通过封装 REST API 提供 Java 应用的模型访问能力。核心机制：同步与异步双客户端、SSE/JSONL 分块流式响应、ResponseAccumulator 流累积辅助、JSON Schema 结构化输出（可从 Java 类自动派生 schema）、Responses 历史规范化工具。支持系统属性/环境变量双配置通道，提供 Kubernetes、Azure Managed Identity、GCP ID token 等工作负载身份认证，另有 openai-java-bedrock 可选构件对接 Amazon Bedrock。要求 Java 8 或更高，经 Maven Central 分发。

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

- 同步/异步客户端与 SSE/JSONL 流式响应处理
- JSON Schema 结构化输出，可从 Java 类派生 schema
- Kubernetes/Azure/GCP 等云环境工作负载身份认证
- 可选 openai-java-bedrock 构件以 AWS 凭证调用 Bedrock 上 OpenAI 兼容 API

## 适用场景

- 在 Java 后端服务中调用 OpenAI 模型生成文本
- 需要流式输出的对话或生成场景
- 在 Kubernetes/Azure/GCP 云环境中用短期令牌替代长期 API key 认证
- 需要模型输出严格符合 JSON 结构的应用

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L50: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L61: Use the optional `openai-java-bedrock` artifact to call OpenAI-compatible APIs on Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 15 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1555 --> 1575
    line [1559, 1556, 1565, 1566, 1567, 1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574]
```

2026-11-02 1,559 → 2026-12-05 1,574（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `74e5b2592fab` · [字段定义](../../DATASET.md)*
