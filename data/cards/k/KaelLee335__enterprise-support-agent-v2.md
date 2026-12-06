# KaelLee335/enterprise-support-agent-v2

⭐ 145 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/KaelLee335/enterprise-support-agent-v2) · 个人维护 · 中文 README

**电商售后场景的 Python 全栈客服 Agent 工程演示**

面向电商售后的 Agent 工程：把订单查询、政策 RAG 问答、物流查询与人工审批组织成带租户边界的工作流，由 FastAPI 与 LangGraph 路由实现，Vue 3 工作台提供客服、订单、审批、知识库、评估与可观测性页面。检索默认用 Chroma，另提供 pgvector 对照；审批通过 LangGraph checkpoint 暂停恢复；评估含路由、安全与 RAG 检索脚本，Langfuse 可选记录链路。模型服务需自配 SiliconFlow API Key，当前不支持 token 流式输出。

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

- 租户与角色隔离的订单/工单/审批工作流（LangGraph 路由 + Bearer 演示令牌）
- Chroma 默认政策 RAG 与 pgvector 隔离向量检索对照，回答附带引用证据
- 人工审批中断/恢复与 MockShop、模拟物流 API、Webhook 幂等
- pytest（243 用例）、路由/安全/RAG 评估脚本与可选 Langfuse 可观测

## 适用场景

- 演示带租户权限与人工审批环节的企业客服 Agent 实现
- 作为 LangGraph + RAG + 评估/可观测的全栈工程参考
- 本地体验订单查询、政策问答、物流轨迹与退款审批流程

## 场景标签

`RAG` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 一个面向电商售后场景的 Python 全栈 Agent 工程演示：把订单查询、政策问答、物流查询与人工审批组织成可观察、可评估、带租户边界的工作流。项目将 Dify 原型迁移为代码实现，覆盖 FastAPI、PostgreSQL、p
> L7: - **业务流程**：身份与租户校验 → FastAPI → LangGraph 路由 → PostgreSQL 订单/工单查询、政策 RAG、模拟物流或审批流程。

## 星数曲线

```mermaid
xychart-beta
    title "KaelLee335/enterprise-support-agent-v2 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-02", "2026-12-06"]
    y-axis "stars" 141 --> 146
    line [142, 143, 145, 145]
```

2026-11-26 142 → 2026-12-06 145（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ccd2068480e3` · [字段定义](../../DATASET.md)*
