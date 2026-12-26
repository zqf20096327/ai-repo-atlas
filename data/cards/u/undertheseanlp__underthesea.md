# undertheseanlp/underthesea

⭐ 1,833 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/undertheseanlp/underthesea) · [官网](http://undertheseanlp.com) · 组织维护

**面向开发者的越南语 NLP 与多供应商 AI Agent 工具包**

开源 Python 工具包，v9.3.0 起定位为带越南语 NLP 能力的 Agentic AI 工具集。Agent 模块零外部依赖（仅 Python stdlib 的 urllib+json），提供 OpenAI/Azure/Anthropic/Gemini 多供应商接入、流式输出、工具调用（12 个内置工具）、多会话上下文交接与自动本地追踪（可选 Langfuse），并支持经 A2A 协议以 ASGI 应用形式对外服务。NLP 模块提供分句、分词、词性标注、NER、关键词抽取、情感分析、翻译、TTS、ASR 等流水线。通过 pip 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多供应商 Agent 支持：OpenAI、Azure OpenAI、Anthropic Claude、Google Gemini，零外部依赖
- 12 个内置工具与自定义工具调用
- 自动本地追踪与可选 Langfuse 集成
- 16 项越南语 NLP 流水线（分词/NER/情感分析/ASR/TTS 等）

## 适用场景

- 构建接入多家 LLM 供应商的 Python Agent 应用
- 对越南语文本做分词、NER、情感分析等处理
- 通过 A2A 协议将 Agent 暴露为 HTTP 服务

## 场景标签

`语音合成` `语音识别` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L31: 🌊 **An Agentic AI Toolkit.** Since v9.3.0, Underthesea is an open-source Agentic AI Toolkit with built-in Vietnames
> L43: Multi-provider AI Agent with **zero external dependencies**. Communicates with LLM APIs using only Python stdlib (`
> L45: **Providers:** OpenAI | Azure OpenAI | Anthropic Claude | Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "undertheseanlp/underthesea 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-26"]
    y-axis "stars" 1820 --> 1834
    line [1821, 1822, 1823, 1824, 1828, 1830, 1831, 1833, 1833]
```

2026-11-27 1,821 → 2026-12-26 1,833（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `43067dfe51ac` · [字段定义](../../DATASET.md)*
