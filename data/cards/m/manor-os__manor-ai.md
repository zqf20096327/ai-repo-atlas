# manor-os/manor-ai

⭐ 137 · Python · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/manor-os/manor-ai) · [官网](https://manorai.xyz) · 组织维护 · 中文 README

**小型团队自托管 AI agent 工作台：任务、工具与人工审批**

以工作区（workspace）为核心边界的自托管 AI 工作台，将聊天、文档、目标、任务、工作流、知识库与设置集中在一个 UI 与运行时中。Agent 通过工具调用循环、技能绑定与工作区上下文执行任务，敏感动作须经人工审批门（HITL）。数据层使用 PostgreSQL+pgvector、Redis、MinIO，配 FastAPI 服务与 Celery worker。模型访问采用 BYOK：provider 密钥配置在用户自己的部署内，无托管模型代理。技术栈：React+Vite 前端、FastAPI 后端、Docker Compose 部署。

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

- BYOK 模型接入，provider 密钥保留在用户部署内
- 人工审批门、范围化工具与审计日志的治理机制
- pgvector 支持的文档知识检索与 MinIO 对象存储
- MCP 服务器目录、Webhook、OAuth/Nango 集成面

## 适用场景

- 让 agent 基于团队知识库执行任务并留下可追溯证据
- 在自动化触及外部系统前强制人工审批
- 小企业把敏感数据留在自有基础设施内使用 AI

## 场景标签

`Agent 框架` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7:  Self-hosted AI workspace for governed agents, tasks, tools, and knowledge.
> L100: |Agent runtime|Tool-calling loop, model routing, skills, workspace context, task execution, and evidence logs.|
> L121: After signing in, add your model provider keys in Settings. Manor AI is BYOK in

## 星数曲线

```mermaid
xychart-beta
    title "manor-os/manor-ai 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 132 --> 138
    line [134, 133, 134, 133, 134, 136, 135, 136, 137, 137]
```

2026-11-24 134 → 2026-12-23 137（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `da5ef285312f` · [字段定义](../../DATASET.md)*
