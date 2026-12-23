# Theepankumargandhi/Multi-Agent-Orchestration

⭐ 24 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Theepankumargandhi/Multi-Agent-Orchestration) · 个人维护

**带引用溯源与答案校验的文档问答研究助手**

基于 LangGraph 状态机（17 个节点）与 FastAPI/React 构建的问答系统：从上传的 PDF/Markdown 与网页检索证据作答，每个事实声明经 grounding 校验映射到证据，无支持或与来源矛盾的声明被移除，全部不成立时拒绝作答。流程含安全审核、路由（文档/网页/计算器/聊天）、网页搜索人工批准、会话记忆与逐句流式输出。内置约 220 项测试、离线评测门禁与答案准确度评测。仓库原为更大的 agent 平台，旧功能保留在 archive 分支。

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

- grounding 校验器逐声明映射证据，拒绝未检索页面的引用并捕捉数字/否定类矛盾
- MCP 服务器模式向 Claude Desktop、Claude Code、Cursor 提供文档搜索与逐条核查两个工具
- 混合检索（向量 + BM25，RRF 融合），嵌入默认本地运行无需 OpenAI key
- 离线评测门禁：路由基准 ≥95%、14 例 grounding 评估、注入/重复证据过滤

## 适用场景

- 对自己上传的 PDF 和 Markdown 文档提问并获得页面级引用
- 让它在回答前核查并剔除无依据或与来源矛盾的声明
- 作为 MCP 服务器给 Claude Desktop/Cursor 提供文档检索与答案核查
- 对近期事件提问并在人工批准后进行网页搜索

## 场景标签

`文档问答` `RAG` `多智能体` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: A research assistant that answers from your documents and the web, cites where each claim came
> L43: The flow is a LangGraph state machine with one node per step (17 in total), served by FastAPI
> L151: **Answer accuracy** is measured by asking the real agent 50 questions (project docs, an uploaded

## 星数曲线

```mermaid
xychart-beta
    title "Theepankumargandhi/Multi-Agent-Orchestration 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-23"]
    y-axis "stars" 22 --> 25
    line [23, 24, 24]
```

2026-11-24 23 → 2026-12-23 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c328f31f2418` · [字段定义](../../DATASET.md)*
