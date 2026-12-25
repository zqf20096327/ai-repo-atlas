# undertheseanlp/underthesea

⭐ 1,833 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/undertheseanlp/underthesea) · [官网](http://undertheseanlp.com) · 组织维护

**内置越南语 NLP 能力的开源 Agentic AI 工具包**

Underthesea 自 v9.3.0 起定位为开源 Agentic AI Toolkit：提供多 Provider 的 AI Agent（零外部依赖，仅用 Python stdlib 与 LLM API 通信），支持流式输出、工具调用（12 个内置工具）、多会话管理、自动追踪（本地 trace 及 Langfuse），并可将 Agent 通过 A2A 协议（JSON-RPC over HTTP+SSE）以 ASGI 应用形式对外服务。同时保留越南语 NLP 模块套件，涵盖分句、分词、词性标注、命名实体识别、情感分析、翻译、TTS、ASR 等流水线。面向越南语 NLP 使用者与 Agent 开发者，以 pip 包分发。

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

- 多 Provider Agent：OpenAI/Azure OpenAI/Anthropic Claude/Google Gemini，零外部依赖实现
- 12 个内置工具（计算器、网络搜索、Wikipedia、文件 I/O、shell、Python 执行）
- A2A 协议服务化：AgentCard 发现、工具调用实时流式返回
- 越南语 NLP 流水线：分词、NER、情感分析、ASR、TTS 等 15 项功能

## 适用场景

- 构建可调用工具并支持多会话的 AI Agent 应用
- 将 Agent 以 A2A 协议暴露为可发现的服务端点
- 对越南语文本做分词、NER、情感分析等 NLP 处理

## 场景标签

`Agent 框架` `语音合成` `语音识别` · 领域:Agent 开发

## 证据(README 行号)

> L31: 🌊 **An Agentic AI Toolkit.** Since v9.3.0, Underthesea is an open-source Agentic AI Toolkit with built-in Vietnames
> L43: Multi-provider AI Agent with **zero external dependencies**. Communicates with LLM APIs using only Python stdlib (`
> L45: **Providers:** OpenAI | Azure OpenAI | Anthropic Claude | Google Gemini

## 星数曲线

```mermaid
xychart-beta
    title "undertheseanlp/underthesea 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-25"]
    y-axis "stars" 1819 --> 1834
    line [1820, 1821, 1822, 1823, 1824, 1828, 1830, 1831, 1833, 1833]
```

2026-11-26 1,820 → 2026-12-25 1,833（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `7edfe2f101bc` · [字段定义](../../DATASET.md)*
