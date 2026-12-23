# opensolon/solon-ai

⭐ 474 · Java · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/opensolon/solon-ai) · [官网](https://solon.noear.org) · 组织维护 · 中文 README

**Java 全场景 AI 开发框架：LLM 调用、RAG、MCP、Agent 编排**

Solon 项目的核心子项目，定位为 Java 生态中的 AI 应用开发框架，将 ChatModel 统一调用接口、Talents 动态技能、RAG 全链路（DocumentLoader/Splitter/EmbeddingModel/RerankingModel）、MCP 服务端与客户端（兼容 legacy 与 modern 两个协议版本）、图驱动 Agent（ReAct 与 Team 协作）以及 YAML 编排的 Ai Flow 整合在一起。兼容 java8 ~ java26，可嵌入 Solon、SpringBoot、Vert.X、Quarkus、jFinal 等框架。通过 Maven 中央仓库分发，提供中英双语文档与可复用的 Agent 示例工程（SolonCode、SolonClaw）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ChatModel 统一接口按方言适配多模型（OpenAI、Gemini、Claude、Ollama、DeepSeek、Dashscope 等）
- MCP 服务器与客户端双协议并存：同一 @ToolMapping 方法同时服务 legacy 与 modern 版本
- RAG 全链路：DocumentLoader、DocumentSplitter、EmbeddingModel、RerankingModel
- 图驱动 Agent 编排：ReAct 反思推理与多 Agent Team 协作，另提供 YAML 编排的 Ai Flow

## 适用场景

- 用 Java 开发通用自主 Agent 与多 Agent 协作编排
- 构建 RAG 知识库问答与智能助手应用
- 在 SpringBoot/Vert.X/Quarkus 等既有框架中嵌入 MCP 服务端或客户端
- 以 YAML 低代码方式编排 RAG、提示词增强与模型调用流程

## 场景标签

`Agent 框架` `多智能体` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Java LLM(tool, talent) & RAG & MCP & Skill & Agent(ReAct, Team) Application development framework
> L9:  It is the same type of development framework as LangChain, LangGraph and LlamaIndex
> L52: Solon AI is one of the core subprojects of the Solon project. It is a full-scenario Java AI development framework, 

## 星数曲线

```mermaid
xychart-beta
    title "opensolon/solon-ai 星数(近 9 点)"
    x-axis ["2026-11-24", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-23"]
    y-axis "stars" 472 --> 478
    line [473, 474, 475, 477, 476, 477, 475, 474, 474]
```

2026-11-24 473 → 2026-12-23 474（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `89be8efdbc8b` · [字段定义](../../DATASET.md)*
