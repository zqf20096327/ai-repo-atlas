# opensolon/solon-ai

⭐ 475 · Java · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/opensolon/solon-ai) · [官网](https://solon.noear.org) · 组织维护 · 中文 README

**Java 开发者的 LLM/RAG/MCP/Agent 应用开发框架**

Solon 项目的核心子项目，提供 Java 8~26 兼容的 AI 应用开发框架：ChatModel 统一接口按方言适配多模型、Talents 动态注入、RAG 全链路（DocumentLoader/Splitter/Embedding/Reranking）、MCP 服务端与客户端（新旧协议并存自动协商）、ReAct/Team Agent 与 YAML 编排的 Ai Flow。可嵌入 Solon、SpringBoot、Vert.X、Quarkus 等框架，通过 Maven 引入使用。自称与 LangChain/LangGraph/LlamaIndex 同类型的 Java 实现。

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

- ChatModel 统一接口，方言适配 OpenAI/Gemini/Claude/Ollama/DeepSeek/Dashscope 等模型
- MCP 服务端与客户端，新旧协议版本并存并由客户端自动协商
- RAG 全链路：DocumentLoader、DocumentSplitter、EmbeddingModel、RerankingModel
- ReAct 反思推理与 TeamAgent 多智能体协作（6 种预设协议）

## 适用场景

- 用 Java 构建 RAG 知识库问答应用
- 在 SpringBoot/Vert.X 等既有 Java 工程中集成 LLM 与 MCP 能力
- 搭建 ReAct 或多智能体协作的 Agent 应用
- 用 YAML 编排 RAG、提示词增强与模型调用的流程

## 场景标签

`Agent 框架` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Java LLM(tool, talent) & RAG & MCP & Skill & Agent(ReAct, Team) Application development framework
> L52: Solon AI is one of the core subprojects of the Solon project. It is a full-scenario Java AI development framework, 
> L182: Solon AI is a full-scenario Java AI development framework that deeply integrates LLM large models, RAG knowledge b

## 星数曲线

```mermaid
xychart-beta
    title "opensolon/solon-ai 星数(近 8 点)"
    x-axis ["2026-11-15", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 472 --> 478
    line [473, 474, 475, 477, 476, 477, 475, 475]
```

2026-11-15 473 → 2026-12-14 475（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `4d3c36454a7c` · [字段定义](../../DATASET.md)*
