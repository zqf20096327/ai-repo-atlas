# lfnovo/esperanto

⭐ 230 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**为开发者提供统一接口调用多家 LLM/嵌入/语音模型的 Python 库**

Python 库，为 15+ 家模型提供商（LLM、Embedding、Reranking、语音转文本、文本转语音）提供一致的调用接口，响应对象标准化，切换提供商无需改动应用代码。所有提供商通过 httpx 直接 HTTP 通信，不依赖各厂商 SDK。提供 AI Factory 工厂模式创建实例与模型发现，支持同步/异步、流式输出、JSON 结构化输出，可转换为 LangChain 聊天模型。经 PyPI 安装，transformers 与 LangChain 为可选依赖。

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

- 统一接口覆盖 LLM、Embedding、Reranking、STT、TTS 五类能力，15+ 提供商
- 通过 httpx 直接 HTTP 调用，无需各厂商 SDK
- AI Factory 创建模型实例与缓存式模型发现
- 同步/异步、流式、JSON schema 输出与 LangChain 转换

## 适用场景

- 在不改代码的前提下切换不同 LLM 提供商
- 为 RAG 应用统一接入多家 embedding 与 reranking 服务
- 通过 OpenAI 兼容端点接入本地部署的模型服务
- 同一套代码同时调用文本转语音与语音转文本 API

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L20: - **Consistent Interface**: Same methods, same response objects, same patterns across all 15+ providers
> L32: - **Unified Interface**: Work with multiple LLM providers using a consistent API

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-21"]
    y-axis "stars" 222 --> 231
    line [223, 224, 225, 226, 228, 229, 230, 230]
```

2026-11-22 223 → 2026-12-21 230（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `93b49eb180aa` · [字段定义](../../DATASET.md)*
