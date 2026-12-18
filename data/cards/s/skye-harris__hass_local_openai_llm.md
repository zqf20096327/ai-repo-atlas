# skye-harris/hass_local_openai_llm

⭐ 328 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/skye-harris/hass_local_openai_llm) · 个人维护

**让 Home Assistant 接入本地 OpenAI 兼容 LLM 服务的集成**

Home Assistant 自定义集成，从 OpenRouter 官方集成 fork 而来，通过统一的 OpenAI 兼容 API 接入各类推理服务（本地如 llama.cpp、Ollama、vLLM、LM Studio、LocalAI，云端如 DeepSeek、Gemini）。提供流式输出的 Conversation Agent、支持 TTS 流与图像输入的 AI Task 实体、并行工具调用、实验性 RAG，并针对 llama.cpp/vLLM/LocalAI 提供专属服务端配置项（思考模式、采样参数、slot 缓存等）。通过 HA Marketplace 或手动复制安装。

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

- 以 OpenAI 兼容 API 统一接入 llama.cpp/Ollama/vLLM 等本地与云端服务，API Key 可留空
- Conversation Agent 流式输出、TTS 流式、自动剥离 <think> 标签与表情
- 针对 llama.cpp/vLLM/LocalAI 的专属配置：思考模式、采样参数、Slot ID、思考 token 预算
- 实验性 RAG、并行工具调用、图像生成（经 StableDiffusion.cpp 测试）

## 适用场景

- 在 Home Assistant 中用本地部署的 LLM 驱动语音助手与对话代理
- 把 llama.cpp / vLLM 服务器接入智能家居的 Assist 工具调用流程
- 为 AI Task 实体配置文本或图像生成任务

## 场景标签

`AI 助手` `语音 Agent` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: # Local OpenAI LLM <small>_(Custom Integration for Home Assistant)_</small>
> L26: **This integration has been forked from Home Assistants OpenRouter integration, with the following changes:**
> L157: ### llama.cpp Configuration

## 星数曲线

```mermaid
xychart-beta
    title "skye-harris/hass_local_openai_llm 星数(近 13 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 313 --> 329
    line [314, 316, 317, 318, 320, 321, 320, 322, 323, 324, 325, 328, 328]
```

2026-11-19 314 → 2026-12-18 328（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `05c63f92b418` · [字段定义](../../DATASET.md)*
