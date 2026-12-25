# ClickHouse/ai-sdk-cpp

⭐ 191 · C++ · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/ClickHouse/ai-sdk-cpp) · 组织维护

**C++ 开发者接入多家 LLM 提供商的统一工具库**

由 ClickHouse 工程师维护的 C++20 AI 工具库，提供统一 API 抽象不同模型提供商的实现差异，覆盖文本生成、流式输出、多轮对话、工具调用（含异步与多步循环）、结构化输出、嵌入与可配置重试。支持 OpenAI、Anthropic、Google Gemini 原生 API，以及可选启用的 Amazon Bedrock（需 AWS SDK）；可通过自定义 base URL 接入任意 OpenAI 兼容 API（如 OpenRouter）。使用 CMake 构建，Bedrock 支持需 CMake 选项开启。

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

- 统一 API 抽象 OpenAI/Anthropic/Gemini 等多家提供商
- 工具调用含多步工具循环、异步工具与可配置重试
- 可选 Bedrock 提供商（Converse API，AWS SDK 依赖）
- 自定义 base URL 接入任意 OpenAI 兼容 API

## 适用场景

- 在 C++ 应用中接入多家 LLM 提供商而无需分别处理其 API 差异
- 构建带工具调用与多步工作流的 AI agent
- 通过 OpenRouter 等 OpenAI 兼容 API 使用多家模型
- 在 AWS 环境中通过 Bedrock 调用 Claude/Titan/Llama 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The AI SDK CPP is a modern C++ toolkit designed to help you build AI-powered applications with popular model provide
> L267: - ✅ **Text Generation**: Generate text completions with OpenAI, Anthropic, Bedrock, and Google Gemini models

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/ai-sdk-cpp 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-03", "2026-12-10", "2026-12-14", "2026-12-25"]
    y-axis "stars" 188 --> 192
    line [190, 189, 190, 191, 191]
```

2026-11-26 190 → 2026-12-25 191（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eb48cf038027` · [字段定义](../../DATASET.md)*
