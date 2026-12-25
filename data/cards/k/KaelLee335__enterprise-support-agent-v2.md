# KaelLee335/enterprise-support-agent-v2

⭐ 150 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/KaelLee335/enterprise-support-agent-v2) · 个人维护 · 中文 README

**电商售后场景的全栈 AI 客服 agent 示范工程**

将 Dify 原型迁移为代码的全栈售后 agent：LangGraph 编排订单查询、政策 RAG 问答、模拟物流查询与退款人工审批中断流，FastAPI 提供接口，Vue 3 工作台含聊天、订单、审批、知识库、评估与可观测页面。租户/角色隔离贯穿数据库与 API，默认检索后端为 Chroma，pgvector 做隔离对照实验，Langfuse 可记录请求与节点轨迹；配套 pytest 回归、路由/安全/RAG 评估脚本与 Docker Compose 三容器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 路由 + 人工审批中断流，审批任务与租户/角色绑定
- 政策 RAG：Chroma 默认后端，pgvector 隔离对照，答案引用校验来自检索证据
- 可观测与评估：Langfuse 追踪、X-Trace-ID、路由/安全/检索评估脚本
- pytest 全量回归与 Docker Compose 三容器（mock-logistics、mock-shop、agent）

## 适用场景

- 搭建带租户隔离的电商售后客服 agent 原型
- 演示退款人工审批工作流与审批人指派
- 对 RAG 检索质量与 agent 路由做回归评估
- 作为 LangChain/LangGraph 全栈工程化参考

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5: A full-stack Python agent demo for e-commerce after-sales: order lookup, policy Q&A, logistics lookup and human appr
> L9: - **Business flow**: identity and tenant check → FastAPI → LangGraph routing → PostgreSQL order/ticket lookup, polic
> L11: - **RAG and tracing**: Chroma is the default retrieval backend for the existing demo; pgvector provides isolated Po

## 星数曲线

```mermaid
xychart-beta
    title "KaelLee335/enterprise-support-agent-v2 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-17", "2026-12-21", "2026-12-24", "2026-12-25"]
    y-axis "stars" 141 --> 151
    line [142, 143, 145, 146, 147, 148, 150, 150]
```

2026-11-26 142 → 2026-12-25 150（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `be2c012d04c2` · [字段定义](../../DATASET.md)*
