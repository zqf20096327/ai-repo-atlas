# mistralai/client-python

⭐ 785 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/mistralai/client-python) · 组织维护

**为开发者提供的 Mistral AI 平台官方 Python SDK**

Mistral AI 平台的官方 Python 客户端库，封装 Chat Completion、Embeddings、Agents、音频（语音/转录）、Batch、Conversations、库与检索索引等 API 操作。支持 uv/pip/poetry 安装，提供同步与异步调用方式，可通过可选 extras（agents、voice-agents、gcp）扩展功能。使用前需配置 Mistral API Key 或服务账号令牌。面向需要在 Python 中接入 Mistral AI 服务的开发者。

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

- 覆盖 Chat/Embeddings/Agents/Audio/Batch/Conversations 等平台的 API 操作
- 提供同步与异步两种调用方式
- 支持 uv/pip/poetry 安装及 uvx 脚本运行
- 支持 Azure AI 与 Google Cloud 部署场景的专用客户端

## 适用场景

- 在 Python 应用中调用 Mistral 的聊天补全与嵌入 API
- 构建基于 Agents 与会话（Conversations）的应用
- 调用语音转录与语音合成接口
- 在 Azure AI 或 Google Cloud 上接入部署的 Mistral 服务

## 场景标签

 · 领域:LLM 基础设施/SDK

## 证据(README 行号)

> L1: # Mistral Python Client
> L31: Mistral AI API: Our Chat Completion and Embeddings APIs specification. Create your account on La Plateforme to get 

## 星数曲线

```mermaid
xychart-beta
    title "mistralai/client-python 星数(近 12 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19"]
    y-axis "stars" 776 --> 786
    line [778, 777, 778, 781, 782, 783, 782, 783, 784, 785, 784, 785]
```

2026-11-20 778 → 2026-12-19 785（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `04a3f9c0e6e6` · [字段定义](../../DATASET.md)*
