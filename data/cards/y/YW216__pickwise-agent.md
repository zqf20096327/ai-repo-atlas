# YW216/pickwise-agent

⭐ 31 · Python · 推送 2026-11-10 · [GitHub](https://github.com/YW216/pickwise-agent) · 个人维护 · 中文 README

**面向 3C 选购场景的多 Agent 推荐助手**

基于 Python/FastAPI 的 3C 商品（笔记本/手机/耳机）选购决策助手，用户以自然语言描述预算与偏好，系统路由至 presale/consult 两个 Agent（手写 ReAct 循环），通过混合检索（Dense+BM25+RRF）查商品与知识库并给出推荐。明确不依赖 LangChain/LangGraph，框架层自研。数据层以 PostgreSQL 为业务真值、Milvus 为检索索引，含上下文压缩、多租户隔离、幂等控制与 231 条规则断言用例的评测体系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 Agent 编排：Router 路由 + SubAgent 手写 ReAct + Blackboard 并行汇总
- 混合检索：bge-m3 Dense 向量 + jieba BM25 + RRF 融合，硬条件 PostgreSQL 真值下推
- 事务式上下文压缩与历史工具调用投影
- 多租户隔离、幂等账本与 SSE 过程可视化

## 适用场景

- 输入预算和用途，让 AI 筛选并对比笔记本/手机/耳机
- 咨询参数科普与售后政策等选购知识
- 在多轮对话中让系统记住我的偏好并跨会话复用

## 场景标签

`多智能体` `RAG` `推荐系统` · 领域:Agent 开发

## 证据(README 行号)

> L24: **PickWise** 是一个面向 3C 商品（笔记本 / 手机 / 耳机）选购的智能决策助手。用户用自然语言描述预算、用途和偏好，系统会理解需求、筛选商品、查询选购知识、对比候选款，并给出有依据的推荐。
> L37: |🔎|**混合检索**|Dense 向量 + BM25 关键词 + RRF 融合，商品库与知识库分库；硬条件以 PostgreSQL 真值下推，不信索引里的旧数据|
> L5:  不依赖 LangChain / LangGraph —— 从会话管理到工具调用，每一层都自己实现

## 星数曲线

```mermaid
xychart-beta
    title "YW216/pickwise-agent 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-26", "2026-12-29"]
    y-axis "stars" 27 --> 32
    line [28, 29, 30, 31, 31]
```

2026-11-30 28 → 2026-12-29 31（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e7e204bbe8d5` · [字段定义](../../DATASET.md)*
