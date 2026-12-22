# lfnovo/esperanto

⭐ 231 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/lfnovo/esperanto) · 个人维护

**为开发者提供 15+ 家 AI 模型供应商的统一 Python 接口**

Python 库，通过统一接口调用多家 LLM、Embedding、Reranking、语音转写与语音合成供应商；基于 httpx 直接发起 HTTP 调用，不依赖厂商 SDK。提供 AI Factory 工厂创建模型实例、模型发现（结果缓存 1 小时）、标准化响应对象、同步/异步调用、流式输出、JSON 模式、任务感知嵌入，以及转换到 LangChain 聊天模型的方法。通过 pip 安装，transformers 与 LangChain 为可选依赖；供应商实例上的 .models 属性已标记弃用，将在 3.0 移除。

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

- 统一接口覆盖 LLM/Embedding/Reranking/STT/TTS 五类能力，切换供应商不改代码
- 基于 httpx 直接调用供应商 API，不依赖厂商 SDK
- 提供 AI Factory 工厂、模型发现与标准化响应对象
- 支持同步/异步、流式输出、JSON 模式与任务感知嵌入

## 适用场景

- 在同一应用中切换多家 LLM 供应商而无需改代码
- 为检索系统统一接入多家 Embedding 与 Reranking 服务
- 通过 OpenAI 兼容端点对接本地部署的推理服务
- 将统一接口的模型转换为 LangChain 聊天模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Esperanto is a powerful Python library that provides a unified interface for interacting with various Large Language
> L32: - **Unified Interface**: Work with multiple LLM providers using a consistent API
> L20: - **Consistent Interface**: Same methods, same response objects, same patterns across all 15+ providers

## 星数曲线

```mermaid
xychart-beta
    title "lfnovo/esperanto 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-18", "2026-12-22"]
    y-axis "stars" 222 --> 232
    line [223, 224, 225, 226, 228, 229, 230, 231]
```

2026-11-23 223 → 2026-12-22 231（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fa23b86dba1b` · [字段定义](../../DATASET.md)*
