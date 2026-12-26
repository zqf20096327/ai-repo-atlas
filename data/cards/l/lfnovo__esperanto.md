# lfnovo/esperanto

⭐ 231 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**为开发者提供统一接口调用多家 AI 模型服务商的 Python 库**

Python 库，通过统一接口访问 15+ 家模型服务商的 LLM、Embedding、Reranking、语音转写与语音合成能力，API 直接走 httpx/websockets 调用而非依赖厂商 SDK。提供 AI Factory 工厂方法创建模型实例、模型发现（结果缓存 1 小时）、标准化响应对象、结构化输出与异步/流式支持；Transformers 提供商支持本地模型。LangChain 集成需手动安装对应 SDK；实例上的 .models 属性将在 3.0 版移除。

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

- AI Factory 统一创建 LLM/Embedding/Reranker/STT/TTS 实例并支持模型发现
- 跨 15+ 提供商的标准化响应对象与结构化 JSON 输出
- 同步/异步与流式调用，直接 HTTP 调用无需厂商 SDK
- 任务感知 Embedding（8 种任务类型）与 OpenAI 兼容端点接入

## 适用场景

- 在多个模型服务商之间切换而不改业务代码
- 统一接入本地 Ollama/vLLM/LM Studio 端点
- 为 RAG 应用统一生成向量和重排序
- 将模型转换为 LangChain 聊天模型使用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L18: - **Standardized Responses**: Switch between any provider (OpenAI ↔ Anthropic ↔ Google ↔ etc.) without changing a s
> L31: - **Unified Interface**: Work with multiple LLM providers using a consistent API

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-26"]
    y-axis "stars" 223 --> 232
    line [224, 225, 226, 228, 229, 230, 231, 231]
```

2026-11-27 224 → 2026-12-26 231（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `097321953371` · [字段定义](../../DATASET.md)*
