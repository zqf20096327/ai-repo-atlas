# lfnovo/esperanto

⭐ 232 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**给开发者的多供应商 LLM/嵌入/TTS 统一 Python 接口**

Python 库，为 15+ 模型供应商（LLM、Embedding、Reranking、语音转文本、文本转语音）提供统一接口与标准化响应对象，可直接切换供应商而无需改应用代码。通过 AI Factory 创建实例与发现模型，支持同步/异步调用、流式输出与 JSON 结构化输出；API 供应商经 httpx 直连，不含厂商 SDK；另提供 LangChain 模型转换。Transformers 本地模型与 MP3 编码为可选依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15+ 供应商统一接口与标准化响应对象，切换不改代码
- 覆盖 LLM、Embedding、Reranking、语音转文本、文本转语音五类能力
- AI Factory 创建实例与模型发现（结果缓存 1 小时）
- 同步/异步、流式输出与 schema 驱动的结构化输出

## 适用场景

- 在不改代码的前提下切换或对比不同 LLM 供应商
- 为 RAG 应用统一接入多来源的 Embedding 与 Reranking
- 本地模型（Ollama/vLLM/Transformers）与云端 API 用同一套代码调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L18: - **Standardized Responses**: Switch between any provider (OpenAI ↔ Anthropic ↔ Google ↔ etc.) without changing a s
> L31: - **Unified Interface**: Work with multiple LLM providers using a consistent API

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 223 --> 233
    line [224, 225, 226, 228, 229, 230, 231, 232, 232]
```

2026-12-03 224 → 2027-01-02 232（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `0f74b0c9af21` · [字段定义](../../DATASET.md)*
