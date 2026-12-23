# lfnovo/esperanto

⭐ 231 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**为开发者统一封装多家 LLM/嵌入/语音/TTS API 的 Python 库**

Python 库，为 15+ 家模型提供商（LLM、Embedding、Reranking、语音转文本、文本转语音）提供一致接口，所有请求通过 httpx 直连 HTTP API，不依赖各厂商 SDK。核心机制包括 AI Factory 工厂创建实例、标准化响应对象、跨提供商 JSON/结构化输出、同步与异步调用、流式响应、任务感知嵌入，以及 .to_langchain() 转换。Transformers 本地后端需额外安装 extras；LangChain 集成需手动装 langchain-core。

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

- AI Factory 统一创建 LLM/Embedding/Reranker 实例并支持模型发现（结果缓存 1 小时）
- 标准化响应对象，跨 15+ 提供商切换无需改代码
- 直连 HTTP（httpx），无需厂商 SDK，同步/异步/流式/JSON 模式
- 任务感知嵌入（RETRIEVAL/CLASSIFICATION 等 8 种任务类型）

## 适用场景

- 在多个 LLM 提供商之间切换而不用改应用代码
- 统一封装 OpenAI 兼容端点（LM Studio/Ollama/vLLM）
- 为 RAG 管道接入多来源嵌入与重排序
- 以同一接口调用语音转写与语音合成服务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L32: - **Unified Interface**: Work with multiple LLM providers using a consistent API
> L175: from esperanto.factory import AIFactory

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 222 --> 232
    line [223, 224, 225, 226, 228, 229, 230, 231, 231]
```

2026-11-24 223 → 2026-12-23 231（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a5d94fa8f0e0` · [字段定义](../../DATASET.md)*
