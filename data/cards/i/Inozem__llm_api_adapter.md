# Inozem/llm_api_adapter

⭐ 26 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Inozem/llm_api_adapter) · [官网](https://llm-api-adapter.dev/) · 个人维护

**统一调用 10+ 家 LLM API 的轻量 Python SDK**

一个轻量、类型化、供应商中立的 Python SDK，直接调用各家 LLM 提供商 API，唯一必需运行时依赖是 requests。提供统一的聊天接口，支持同步/异步请求、流式输出、工具调用、结构化输出、图像与文档输入，以及规范化的用量与错误处理，并包含用量与成本追踪。核心内置 OpenAI、Anthropic、Google Gemini，其余提供商（Mistral、xAI、Qwen、Kimi、DeepSeek、Z.ai、Infomaniak）以可选包形式提供。要求 Python 3.10+，面向直接对接多家 LLM API 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接调用提供商 API，唯一必需运行时依赖为 requests
- 支持流式、工具调用、结构化输出、图像与 PDF 输入
- 内置 OpenAI/Anthropic/Gemini，其余提供商为可选包
- 提供规范化的用量、成本追踪与错误处理

## 适用场景

- 用统一接口在多提供商之间切换调用 LLM
- 在项目中追踪 LLM 调用的用量与成本
- 需要流式输出与工具调用的应用开发

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: LLM API Adapter is a lightweight, typed, provider-neutral Python SDK that calls provider APIs directly through a con
> L35: Core includes OpenAI, Anthropic and Google Gemini. Other integrations are optional packages. The provider index lin

## 星数曲线

```mermaid
xychart-beta
    title "Inozem/llm_api_adapter 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2026-12-23 26 → 2026-12-26 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3ebc879be5bc` · [字段定义](../../DATASET.md)*
