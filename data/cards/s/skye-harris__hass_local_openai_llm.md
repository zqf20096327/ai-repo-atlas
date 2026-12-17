# skye-harris/hass_local_openai_llm

⭐ 328 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/skye-harris/hass_local_openai_llm) · 个人维护

**让 Home Assistant 接入本地 OpenAI 兼容 LLM 服务**

一个 Home Assistant 自定义集成，从官方 OpenRouter 集成 fork 而来，允许通过 OpenAI 兼容 API 使用本地或云端推理服务（llama.cpp、vLLM、LM Studio、Ollama、LocalAI 等）。相比原版增加：服务器 URL 配置、API key 可选、流式响应、TTS 流式、图片输入与图片生成、并行工具调用、实验性 RAG、对话历史裁剪、温度控制，并为 DeepSeek、llama.cpp、LocalAI、vLLM 提供专属配置节（思考模式、采样参数、slot 绑定、思考 token 预算等）。通过 HACS 或手动复制安装，需 Home Assistant 的 Assist 具备较大上下文（建议至少 10k）。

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

- 接入任意 OpenAI 兼容 API，API key 可留空
- 为 llama.cpp/vLLM/LocalAI/DeepSeek 提供专属服务器类型配置
- 支持流式响应、图片输入/生成、并行工具调用与实验性 RAG
- 提供面向语音请求的基准测试 API 与完成事件（含用量/耗时）

## 适用场景

- 在家居自动化中用本地推理服务驱动对话助手
- 通过 Assist 语音助手用自然语言控制设备
- 为 AI Task 实体接入文本与图像生成

## 场景标签

`AI 助手` `图像生成` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: # Local OpenAI LLM <small>_(Custom Integration for Home Assistant)_</small>
> L25: **This integration has been forked from Home Assistants OpenRouter integration, with the following changes:**
> L82: - The Server URL must be a fully qualified URL pointing to an OpenAI-compatible API.

## 星数曲线

```mermaid
xychart-beta
    title "skye-harris/hass_local_openai_llm 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 313 --> 329
    line [314, 316, 317, 318, 320, 321, 320, 322, 323, 324, 325, 328, 328]
```

2026-11-18 314 → 2026-12-17 328（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d4ee57f2dda4` · [字段定义](../../DATASET.md)*
