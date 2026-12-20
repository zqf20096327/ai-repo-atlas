# JaJum/agentic-rag-ecommerce

⭐ 4 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/JaJum/agentic-rag-ecommerce) · 个人维护 · 中文 README

**电商智能客服 Agent 原型：工具编排 RAG 问答与轨迹回放**

以 LangGraph 状态机为核心的电商客服原型：每个问题先路由到闲聊、快速 RAG 或工具循环三条路径，Agent 依次调用知识检索、商品参数、对比、订单、售后、转人工 6 个工具，回答带编号引用可回链原始知识块。每次运行的节点与工具调用持久化落库，前端可回放轨迹并展示路由分布、工具成功率与 P95 延迟。附带固定种子生成的 72 商品/164 chunk 数据集与 48 条评测集；Lite 模式用 SQLite+BM25+Mock LLM 离线跑通，无需 API Key、GPU 或 MySQL。作者在已知限制中声明评测集规模有限且存在过拟合风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 编排三条路由路径：闲聊 / 快速 RAG / 工具循环
- 6 个业务工具，支持失败澄清、超时与降级控制
- 全链路轨迹落库，SSE 实时推送并可在 UI 回放
- Lite 模式一条命令离线运行（SQLite + BM25 + Mock LLM）

## 适用场景

- 为电商客服场景搭建带工具调用与引用溯源的问答系统
- 学习 LangGraph Agent 的路由、工具循环与降级实现
- 离线复现和评测 Agentic RAG 应用的完整链路

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L3:  基于 LangGraph + LangChain 的电商知识库智能客服：把「RAG 问答」升级成「会选工具、会多步查询、可回放轨迹」的 Agent 应用。
> L15: An Agentic RAG customer-service prototype for e-commerce. A LangGraph state machine routes each question to chit-ch
> L25: - **三层模型可插拔**：LLM / Embedding / Rerank 各自独立选 provider——LLM 支持任意 OpenAI 兼容接口（DeepSeek / OpenAI / Kimi / 智谱 / Ollama）

## 星数曲线

```mermaid
xychart-beta
    title "JaJum/agentic-rag-ecommerce 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 5
    line [4, 3, 4, 4]
```

2026-12-09 4 → 2026-12-20 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `2b5b14bac53e` · [字段定义](../../DATASET.md)*
