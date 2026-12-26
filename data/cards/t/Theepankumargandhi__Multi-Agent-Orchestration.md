# Theepankumargandhi/Multi-Agent-Orchestration

⭐ 24 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Theepankumargandhi/Multi-Agent-Orchestration) · 个人维护

**面向文档问答的研究助手：核验每条声明并标注页码出处**

基于 LangGraph 状态机（17 个节点）与 FastAPI/React 构建的研究助手：对上传的 PDF/Markdown 做混合检索（向量+BM25、RRF 融合），回答经 grounding 校验器逐句匹配证据，无支持或矛盾声明被剔除，无证据时拒绝作答。支持经用户审批的网页搜索、计算器算术、逐用户会话持久化与文档上传隔离（按属主标记 chunk）。内置 Check an answer 功能可在无 LLM 参与下核验外部回答（前 12 条声明，确定性输出）。需 Python 3.11+ 与 Node 22.12+，需 Groq 或 OpenAI API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- grounding 校验器逐句映射声明到证据并剔除矛盾/无据内容
- Check an answer 无 LLM 参与，核验免费且结果确定
- MCP server 可供 Claude Desktop、Claude Code、Cursor 调用同一核验功能
- 本地嵌入后端（RAG_EMBEDDING_BACKEND=local）无需 OpenAI key

## 适用场景

- 对上传的 PDF/Markdown 提问并获取带页码引用的回答
- 核验其他聊天机器人或同事给出的答案是否被文档支持
- 在 HF Spaces 上部署限量公共演示实例

## 场景标签

`文档问答` `RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: CiteRight checks the answer before you see it. Every factual claim is matched against the evidence
> L45: The flow is a LangGraph state machine with one node per step (17 in total), served by FastAPI
> L50: You need Python 3.11+, Node 22.12+ and a free Groq API key

## 星数曲线

```mermaid
xychart-beta
    title "Theepankumargandhi/Multi-Agent-Orchestration 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-26"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-27 23 → 2026-12-26 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `2abe4c223614` · [字段定义](../../DATASET.md)*
