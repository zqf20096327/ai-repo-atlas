# manor-os/manor-ai

⭐ 133 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/manor-os/manor-ai) · [官网](https://manorai.xyz) · 组织维护 · 中文 README

**给中小团队的自托管 AI agent 工作台：带审批与审计**

自托管的 AI 工作空间应用，将聊天、文档、agent、目标、任务、工作流、知识检索整合在统一运行时中。关键机制包括：BYOK 模型密钥由部署方自持、敏感操作前的人工审批门（HITL）、作用域受限的工具绑定、审计日志与任务证据留存。技术栈为 FastAPI + Celery + PostgreSQL/pgvector + Redis + MinIO，通过 Docker Compose 部署。公共仓库面向自托管与本地评估，托管云服务与本仓库分开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BYOK：模型密钥配置在用户自己的部署中，无需托管模型代理
- 人工审批门与拒绝策略，敏感操作执行前暂停
- pgvector 知识检索与 MinIO 对象存储，数据留在自有基础设施
- MCP 目录、Webhook、OAuth/Nango 等集成接口

## 适用场景

- 让 agent 基于团队文档与知识执行任务并留存证据
- 自动化流程中要求人工审批后才触碰关键数据
- 将业务数据保持在自有基础设施内的 AI 工作空间

## 场景标签

`多智能体` `工作流自动化` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted AI workspace for governed agents, tasks, tools, and knowledge.
> L97: |AI workspace|Chat, goals, tasks, documents, knowledge, reports, agents, and settings in one self-hosted UI.|
> L99: |BYOK model access|Provider keys are configured in your deployment; Manor AI does not require a hosted model proxy.

## 星数曲线

```mermaid
xychart-beta
    title "manor-os/manor-ai 星数(近 10 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-10", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 131 --> 160
    line [158, 157, 158, 142, 133, 134, 133, 134, 133, 133]
```

2026-11-02 158 → 2026-12-05 133（-25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b829da399606` · [字段定义](../../DATASET.md)*
