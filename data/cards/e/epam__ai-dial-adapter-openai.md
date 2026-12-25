# epam/ai-dial-adapter-openai

⭐ 18 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/epam/ai-dial-adapter-openai) · [官网](https://dialx.ai) · 组织维护

**将 Azure OpenAI 等模型接入 AI DIAL API 的适配器**

实现 AI DIAL API 的 LLM 适配器，把 Azure OpenAI 的多种上游 API（Chat Completions、Responses、Images、Video/Sora、Audio TTS/STT、AI Foundry）统一转换为 DIAL Chat Completions API，供 DIAL Core 调用。也支持 OpenAI Platform 与 Amazon Bedrock OpenAI 端点作为上游。每个适配器运行在独立容器中，通过 DIAL Core JSON 配置声明模型与上游部署，模型名取自 URL 路径、请求头或请求体。不含模型本身，仅做协议转换与转发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Azure OpenAI 多种上游 API 统一转换为 DIAL Chat Completions API
- 覆盖 Chat/Responses/Images/Video(Sora 1、2)/Audio TTS 与 STT 多模态端点
- 支持 OpenAI Platform 与 Amazon Bedrock OpenAI 端点作为上游
- 通过 DIAL Core JSON 配置与 overrideName 解耦 DIAL 模型 id 与上游部署 id

## 适用场景

- 在 DIAL 平台中统一接入 Azure OpenAI 的对话、图像与视频生成模型
- 让 DIAL Core 以统一协议调用部署在 Azure AI Foundry 上的开源模型
- 通过适配器代理访问 Amazon Bedrock 上的 OpenAI 模型

## 场景标签

 · 领域:LLM 基础设施/协议适配

## 证据(README 行号)

> L15: LLM Adapters unify the APIs of respective LLMs to align with the Unified Protocol of DIAL Core. Each Adapter operat
> L17: The project implements AI DIAL API for language models from Azure OpenAI.
> L55: The adapter is able to convert certain upstream APIs to the DIAL Chat Completions API *(which is an extension of Az

## 星数曲线

```mermaid
xychart-beta
    title "epam/ai-dial-adapter-openai 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `400ecb1e4f5a` · [字段定义](../../DATASET.md)*
