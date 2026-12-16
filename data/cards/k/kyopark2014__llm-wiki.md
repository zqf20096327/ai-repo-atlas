# kyopark2014/llm-wiki

⭐ 15 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kyopark2014/llm-wiki) · 个人维护

**以 Web Agent 与知识图谱替代 RAG/向量库查询本地语料的应用**

基于 Karpathy 提出的用结构化 Markdown 作为 LLM 知识源的方法，将 llm-wiki 实现为 Web Agent + 自动知识图谱：FastAPI + React Web UI，同进程内用 LangGraph 运行 ReAct Agent，支持 MCP 工具与 Skill 配置、SSE 流式聊天与文件上传。Pipeline 从对话 tasks.db 或 Wiki 源文件夹导出 corpus，经 LLM 语义抽取生成 graph.json，以三种可视化模式（Force Atlas / Neo4j Explore / Holistic View）渲染并提供文档检索。文档抽取通过 LiteLLM gateway 或 Bedrock Converse 调用 LLM。README 为韩文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG/向量数据库非必需，以知识图谱遍历 + 原文摘录补强回答
- 双图架构：Knowledge Graph（来自对话）与 Wiki Graph（来自源文件夹）
- graph.json 三种渲染模式与内置自然语言文档检索面板
- EXTRACTED/INFERRED/AMBIGUOUS 置信度标签与 Leiden/Louvain 社区聚类

## 适用场景

- 不搭建向量库的情况下为本地语料构建可查询知识图谱
- 在聊天 Agent 中通过 wiki/graph memory MCP 检索自有知识
- 可视化探索文档或代码之间的引用与依赖关系

## 场景标签

`知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L5: OpenAI 공동 창업자이자 Tesla 전 AI 리드인 **Andrej Karpathy**는 구조화된 Markdown을 이용해 로컬에서 LLM Wiki를 활용하여 데이터를 조회하는 방법을 제안하였습니다. RA
> L7: Web UI는 **FastAPI + React**이며, Agent는 **같은 프로세스**의 LangGraph로 실행합니다. 별도 AgentCore Runtime 없이 로컬에서 동작합니다.
> L12: |Agent|`application/chat.py` → `langgraph_agent.py`|LangGraph ReAct + MCP + Skills|

## 星数曲线

```mermaid
xychart-beta
    title "kyopark2014/llm-wiki 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-14 15 → 2026-12-16 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `a01d0fb3f4a3` · [字段定义](../../DATASET.md)*
