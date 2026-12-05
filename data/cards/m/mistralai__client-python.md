# mistralai/client-python

⭐ 784 · Python · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/mistralai/client-python) · 组织维护

**Mistral AI 平台的官方 Python SDK 客户端库**

面向 Python 开发者的 Mistral AI 平台客户端库，封装 Chat Completion、Embeddings、Agents、音频（语音合成/转录）、批处理任务、连接器、对话与文档库等 API 的调用方法。支持 uv/pip/poetry 安装，提供同步与异步调用示例，可额外安装 agents、voice-agents、gcp 等扩展依赖。凭证通过 MISTRAL_API_KEY 环境变量或服务账号 token 文件配置，并支持在 Azure AI 与 Google Cloud Vertex AI 上部署的 Mistral 端点。使用需拥有 Mistral AI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Chat Completion、Embeddings、Agents、音频、批处理等 API 方法
- 支持同步与异步请求调用
- 支持 Azure AI 与 Google Cloud 部署端点的客户端（MistralAzure/MistralGCP）
- 支持 API key、服务账号 token 文件与每请求 Authorization 头多种凭证方式

## 适用场景

- 在 Python 应用中调用 Mistral 的聊天补全与嵌入 API
- 构建基于 Mistral Agents 的对话与语音代理应用
- 在 Azure 或 GCP 云端点上通过 SDK 访问 Mistral 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Mistral Python Client
> L31: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get 
> L42: The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-python 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-05"]
    y-axis "stars" 772 --> 785
    line [773, 774, 773, 774, 775, 776, 777, 778, 777, 778, 781, 782, 783, 782, 783, 784, 784]
```

2026-11-02 773 → 2026-12-05 784（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `bc5e6cd870e8` · [字段定义](../../DATASET.md)*
