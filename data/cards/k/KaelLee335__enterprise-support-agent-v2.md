# KaelLee335/enterprise-support-agent-v2

⭐ 145 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/KaelLee335/enterprise-support-agent-v2) · 个人维护 · 中文 README

**电商售后场景的 Python Agent 全栈演示工程**

面向电商售后的 Python 全栈 Agent 演示：FastAPI 提供 API，LangGraph 组织订单查询、政策 RAG 问答、模拟物流与人工审批工作流，Vue 3 工作台含智能客服、订单、审批、知识库、评估与可观测性页面。带租户隔离与角色权限校验，退款审批通过 checkpoint 暂停并由指定审批人恢复；政策回答要求引用检索证据并核对来源。提供 pytest、GitHub Actions、Docker Compose 部署，可选用 Langfuse 记录请求与模型调用，含多个评估脚本与本地验证快照记录。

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

- LangGraph 工作流覆盖订单查询、政策 RAG、模拟物流与人工审批中断恢复
- 租户与角色隔离：固定演示令牌复现 Customer/Service/Approver/Admin 边界
- 政策回答携带检索证据并核对引用是否来自本次检索结果
- Docker Compose 一键启动 mock-logistics、mock-shop 与 Agent 三容器，含 Langfuse 可选观测

## 适用场景

- 作为 LangChain/LangGraph 构建 Agent 工作流的参考工程运行学习
- 演示带租户权限与人工审批环节的售后客服流程
- 对 RAG 检索质量与 Agent 路由做标注评估和 OOS 回归

## 场景标签

`Agent 框架` `RAG` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Enterprise Support Agent V2｜企业售后智能客服 Agent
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3fbc4f61297f` · [字段定义](../../DATASET.md)*
