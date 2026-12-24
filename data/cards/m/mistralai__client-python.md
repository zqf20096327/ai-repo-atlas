# mistralai/client-python

⭐ 785 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/mistralai/client-python) · 组织维护

**Mistral AI 平台的官方 Python SDK**

面向 Mistral AI 平台的 Python 客户端库，封装 Chat Completion、Embeddings、Agents、音频（语音/转录）、批处理、对话管理、连接器与检索索引等 API 资源。需配置 Mistral API Key（支持环境变量、服务账号令牌、按请求头等多种凭证解析顺序），提供同步与异步两种调用方式。通过 uv/pip/poetry 安装，agents 与 voice-agents 功能需额外 extra 依赖，并要求 Python 3.10+。另提供 Azure AI 与 Google Cloud 部署场景的接入用法。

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

- 封装 Mistral 平台的 Chat/Embeddings/Agents/Audio/Batch/Conversations/Connectors 等 API 资源
- 支持同步与异步调用，以及流式输出
- 多凭证解析顺序：请求头、api_key 参数、服务账号令牌文件、环境变量
- 提供 Azure AI 与 Google Cloud Vertex AI 场景的专用客户端

## 适用场景

- 在 Python 应用中调用 Mistral 的聊天补全与嵌入 API
- 构建使用 Mistral Agents 与语音代理的应用
- 在 Azure AI 或 Google Cloud 上调用部署的 Mistral 模型
- 批量任务、对话管理与文档库等平台功能的程序化操作

## 场景标签

 · 领域:LLM 基础设施/客户端 SDK

## 证据(README 行号)

> L1: # Mistral Python Client
> L31: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get 
> L42: The SDK can be installed with *uv*, *pip*, or *poetry* package managers.

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-python 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 777 --> 786
    line [778, 781, 782, 783, 782, 783, 784, 785, 784, 785, 785]
```

2026-11-25 778 → 2026-12-24 785（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `134b0232ae8b` · [字段定义](../../DATASET.md)*
