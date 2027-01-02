# kyopark2014/llm-wiki

⭐ 15 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/kyopark2014/llm-wiki) · 个人维护

**以知识图谱为数据源的本地 Web Agent 应用**

基于 Andrej Karpathy 提出的结构化 Markdown 本地 LLM Wiki 概念实现的应用：以 FastAPI + React 提供 Web UI，LangGraph 在同一进程内以 ReAct 循环运行 Agent，支持 Skill 与 MCP 工具、SSE 流式聊天与文件上传。核心机制是从对话（tasks.db）与本地语料中经 LLM 语义抽取生成 graph.json，渲染为 Force Atlas / Neo4j Explore / Holistic View 三种可视化模式，并提供图上文档检索，无需向量 DB 或嵌入索引。README 为韩文。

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

- 对话与 Wiki 语料双图生成：tasks.db → corpus → LLM 抽取 → graph.json → HTML
- 三种可视化模式（Force Atlas / Neo4j Explore / Holistic View）共用同一 graph.json
- EXTRACTED/INFERRED/AMBIGUOUS 三级置信度标签标注图谱边类型
- 图遍历（BFS/DFS）加原文 excerpt 做文档检索，无需嵌入索引

## 适用场景

- 在本地把个人文档与对话积累成可检索的知识图谱
- 不开 RAG/向量库的情况下让 Agent 查询本地语料
- 以可视化图谱浏览文档与代码之间的引用、调用等关系

## 场景标签

`Agent 框架` `知识图谱` `RAG` `文档问答` · 领域:Agent 开发

## 证据(README 行号)

> L5: OpenAI 공동 창업자이자 Tesla 전 AI 리드인 **Andrej Karpathy**는 구조화된 Markdown을 이용해 로컬에서 LLM Wiki를 활용하여 데이터를 조회하는 방법을 제안하였습니다. RA
> L7: Web UI는 **FastAPI + React**이며, Agent는 **같은 프로세스**의 LangGraph로 실행합니다. 별도 AgentCore Runtime 없이 로컬에서 동작합니다.
> L12: |Agent|`application/chat.py` → `langgraph_agent.py`|LangGraph ReAct + MCP + Skills|

## 星数曲线

```mermaid
xychart-beta
    title "kyopark2014/llm-wiki 星数(近 2 点)"
    x-axis ["2026-12-14", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-14 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `03b20b0215d5` · [字段定义](../../DATASET.md)*
