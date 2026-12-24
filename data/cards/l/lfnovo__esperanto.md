# lfnovo/esperanto

⭐ 231 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**为 Python 开发者提供多家 LLM/嵌入/语音供应商的统一接口**

一个 Python 库，为 20+ 家 AI 模型供应商提供统一调用接口，覆盖四类能力：LLM 对话生成、Embedding、Reranking、语音转文字与文字转语音。各供应商返回标准化响应对象，切换供应商无需改动应用代码；通过 httpx 直接调用 API，不依赖各厂商 SDK。提供 AI Factory 工厂方法创建模型实例、模型发现（结果缓存 1 小时）、流式输出、JSON 模式、任务感知嵌入，并可转换为 LangChain 聊天模型。Transformers 本地模型与 MP3 编码为可选依赖。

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

- 统一接口覆盖 20+ 供应商的 LLM/Embedding/Reranking/STT/TTS
- 标准化响应对象，供应商间切换不改应用代码
- AI Factory 工厂方法与带缓存的模型发现
- LangChain 集成（.to_langchain()）与异步/流式支持

## 适用场景

- 在多个 LLM 供应商之间切换而不重写业务代码
- 统一接入多家嵌入与重排序供应商做检索
- 本地通过 Ollama/vLLM 端点调用自部署模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L32: - **Unified Interface**: Work with multiple LLM providers using a consistent API

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 222 --> 232
    line [223, 224, 225, 226, 228, 229, 230, 231, 231]
```

2026-11-25 223 → 2026-12-24 231（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `09cc15b5616f` · [字段定义](../../DATASET.md)*
