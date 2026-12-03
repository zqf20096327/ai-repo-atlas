# Harmeet10000/AgentNexus-LangChain-FastAPI

⭐ 52 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Harmeet10000/AgentNexus-LangChain-FastAPI) · 个人维护

**面向法律合同的租户隔离、人在回路的 AI 分析服务**

基于 LangGraph 的多租户法律合同分析服务：合同文档经 Celery 队列做受限摄取，切分为带索引、页码与版本号的规范块；检索采用 BM25/pg_trgm 与 pgvector 混合融合，并受服务端授权范围约束。风险、合规与深度研究子代理在 ≤7 工具投影内运行，输出须经证据句柄与蕴含校验的接地门控，计划审批与报告评审以 LangGraph 中断实现人在回路。运行依赖 Postgres/Timescale、RabbitMQ、Redis、Neo4j、MongoDB、R2 等基础设施，可用云托管替代。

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

- 证据句柄机制：服务端签发的 TTL 限定句柄，每次读取重新授权
- 强制接地门控：句柄成员校验→引文子串检查→蕴含校验
- 105 案例、23 类别、双人标注的评估语料，CI 中运行校验门控
- 计划审批与报告评审为 LangGraph 中断，恢复时重新解析授权

## 适用场景

- 初创公司审查供应商合同中的单边条款与无限责任条款
- 跟踪合同截止日期与印花税、管辖权一致性检查
- 搭建需要授权隔离与可回放状态管理的 agent 服务

## 场景标签

`RAG` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L3: Tenant-aware, human-in-the-loop legal contract analysis on LangGraph. Saul ingests
> L52: - **Grounded specialist analysis** — risk, compliance and deep-research sub-agents
> L55: - **Human-in-the-loop by construction** — plan approval and report review are

## 星数曲线

```mermaid
xychart-beta
    title "Harmeet10000/AgentNexus-LangChain-FastAPI 星数(近 3 点)"
    x-axis ["2026-10-31", "2026-11-29", "2026-12-03"]
    y-axis "stars" 50 --> 53
    line [51, 52, 52]
```

2026-10-31 51 → 2026-12-03 52（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `6f7c4367bb99` · [字段定义](../../DATASET.md)*
