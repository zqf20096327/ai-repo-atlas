# openai/openai-java

⭐ 1,579 · Kotlin · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/openai/openai-java) · 组织维护

**OpenAI 官方 Java SDK：在 Java 应用中调用 OpenAI API**

OpenAI 官方发布的 Java 库，封装对 OpenAI REST API 的访问，主接口为 Responses API，支持从 Java 类派生 JSON schema 的结构化输出、同步/异步客户端、SSE/JSONL 流式响应与流累加器、Responses 历史本地归一化。通过 Gradle/Maven 安装，要求 Java 8+。支持系统属性与环境变量配置、多云工作负载身份认证（K8s/Azure/GCP）与 X.509 证书交换，并提供 openai-java-bedrock 附加构件以 AWS 凭证调用 Bedrock 上的 OpenAI 兼容 API。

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

- 官方 Java SDK，Maven Central 发布，提供 Responses-only 精简依赖
- 同步/异步客户端与流式响应（StreamResponse/ResponseAccumulator）
- 工作负载身份认证：K8s 服务账号、Azure Managed Identity、GCP ID token、X.509 证书
- 结构化输出：从 Java 类派生 JSON schema 并反序列化为实例

## 适用场景

- 在 Java 后端服务中接入 OpenAI 模型生成文本
- 在 Kubernetes/Azure/GCP 云环境用短生命周期凭证认证而非长期 API key
- 需要流式输出或结构化 JSON 输出的应用开发

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L6: The OpenAI Java SDK provides convenient access to the OpenAI REST API from applications written in Java.
> L57: The primary API for interacting with OpenAI models is the Responses API. You can generate text from the model with 
> L68: Use the optional `openai-java-bedrock` artifact to call OpenAI-compatible APIs on Amazon Bedrock

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-java 星数(近 15 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 1564 --> 1580
    line [1565, 1566, 1569, 1570, 1571, 1573, 1571, 1570, 1573, 1574, 1575, 1574, 1577, 1579, 1579]
```

2026-11-15 1,565 → 2026-12-14 1,579（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `275013a64d3b` · [字段定义](../../DATASET.md)*
