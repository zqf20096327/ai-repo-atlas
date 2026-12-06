# skye-harris/hass_local_openai_llm

⭐ 324 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/skye-harris/hass_local_openai_llm) · 个人维护

**Home Assistant 集成：接入本地 OpenAI 兼容 LLM 服务**

一个 Home Assistant 自定义集成，从官方 OpenRouter 集成 fork 而来，允许用户使用通用的 OpenAI 兼容 API 服务（llama.cpp、vLLM、Ollama、LM Studio、LocalAI 等）作为对话代理与 AI Task 实体。API Key 可留空以适配无需鉴权的本地服务；提供流式响应、TTS 流式、工具调用、并行工具调用、实验性 RAG、图像/图像生成、思考模式控制等功能，并针对 llama.cpp/vLLM/LocalAI/DeepSeek 提供专属服务端配置项。通过 HACS 或手动复制安装，需在 Home Assistant UI 中配置。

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

- 支持 OpenAI 兼容 API 的本地/云端 LLM 服务接入，API Key 可选
- 为 llama.cpp、vLLM、LocalAI、DeepSeek 提供专属服务端配置（思考模式、采样参数、slot 固定等）
- 支持工具调用、并行工具调用、实验性 RAG 与图像输入/生成
- 流式响应、TTS 流式、<think> 标签剥离与对话历史裁剪

## 适用场景

- 让 Home Assistant 语音助手通过本地推理服务驱动对话控制
- 在智能家居自动化中使用 AI Task 实体做文本/图像生成
- 使用 llama.cpp/vLLM 等本地服务替代云端 LLM API

## 场景标签

`AI 助手` `语音 Agent` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L1: # Local OpenAI LLM <small>_(Custom Integration for Home Assistant)_</small>
> L3: **Allows use of generic OpenAI-compatible LLM services, such as (but not limited to):**
> L18: **This integration has been forked from Home Assistants OpenRouter integration, with the following changes:**

## 星数曲线

```mermaid
xychart-beta
    title "skye-harris/hass_local_openai_llm 星数(近 16 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06"]
    y-axis "stars" 300 --> 326
    line [302, 307, 309, 310, 313, 314, 316, 317, 318, 320, 321, 320, 322, 323, 324, 324]
```

2026-11-06 302 → 2026-12-06 324（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `659c31cd3fe7` · [字段定义](../../DATASET.md)*
