# ClickHouse/ai-sdk-cpp

⭐ 189 · C++ · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/ClickHouse/ai-sdk-cpp) · 组织维护

**C++ 开发者构建 AI 应用/Agent 的统一 SDK 库**

由 ClickHouse 工程师发布的 C++20 库，为构建 AI 应用与 Agent 提供统一 API，屏蔽 OpenAI、Anthropic、Google Gemini 等不同 provider 的实现差异。覆盖文本生成、流式输出、多轮对话、function calling、多步工具循环、异步工具、结构化输出与可配置重试；Bedrock 接入需启用 AWS SDK 并以 CMake 选项开启。安装需 C++20 编译器与 CMake 3.16+，模型名直接透传给 provider，无内置模型。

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

- 统一 API 接入 OpenAI、Anthropic、Google Gemini，支持 OpenAI 兼容端点（如 OpenRouter）
- function calling 与多步工具循环、异步工具并行执行
- Amazon Bedrock 集成（Converse API，可选启用 AWS SDK）
- 流式输出、结构化输出与指数退避重试配置

## 适用场景

- 用 C++ 构建调用多家大模型的聊天或 Agent 应用
- 在 C++ 服务中接入 function calling 与多步工具工作流
- 通过 OpenAI 兼容 base URL 使用 OpenRouter 等聚合服务

## 场景标签

`Agent 框架` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: The AI SDK CPP is a modern C++ toolkit designed to help you build AI-powered applications with popular model provide
> L9: - **Unified API**: Work with multiple AI providers through a single, consistent interface
> L249: - ✅ **Text Generation**: Generate text completions with OpenAI, Anthropic, Bedrock, and Google Gemini models

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/ai-sdk-cpp 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-12-03", "2026-12-06"]
    y-axis "stars" 188 --> 191
    line [189, 190, 189, 189]
```

2026-11-06 189 → 2026-12-06 189（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2b3849e4d9e3` · [字段定义](../../DATASET.md)*
