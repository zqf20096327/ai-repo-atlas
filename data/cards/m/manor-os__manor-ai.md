# manor-os/manor-ai

⭐ 138 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/manor-os/manor-ai) · [官网](https://manorai.xyz) · 组织维护 · 中文 README

**给团队的自托管 AI 工作台：让 agent 在自有文档与工具上受治理地运行**

自托管的 AI 工作区平台，将聊天、文档、目标、任务、知识、报告、agent 与设置整合到一个运行时中。agent 通过工具调用循环、技能绑定与工作区上下文执行任务，敏感操作经人工审批门暂停。知识检索基于 PostgreSQL + pgvector，文件存储用 MinIO，后台任务由 Celery worker 执行。采用 BYOK 模式，模型密钥配置在用户自己的部署中；通过 Docker Compose 部署整套栈。许可为 Sustainable Use License，托管云与商业部署独立于本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人工审批门（HITL）与作用域工具、审计日志组成的治理机制
- BYOK 模型接入：密钥留在自有部署，无需托管模型代理
- pgvector 知识检索 + MinIO 对象存储 + 沙箱隔离执行
- FastAPI API 运行时与 React Web UI、Celery worker 构成的完整栈

## 适用场景

- 团队在自有基础设施上运行 agent 处理内部文档与任务
- 自动化流程需要敏感操作经人工审批后才执行
- 以 CRM、多用户与 Entity 隔离方式向客户提供同实例服务

## 场景标签

`多智能体` `工作流自动化` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L99: |Agent runtime|Tool-calling loop, model routing, skills, workspace context, task execution, and evidence logs.|
> L100: |BYOK model access|Provider keys are configured in your deployment; Manor AI does not require a hosted model proxy
> L139: |API runtime|FastAPI service with auth, RBAC, audit logging, OpenAPI docs, and workspace APIs.|

## 星数曲线

```mermaid
xychart-beta
    title "manor-os/manor-ai 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 132 --> 139
    line [134, 133, 134, 136, 135, 136, 137, 136, 137, 138, 138]
```

2026-12-03 134 → 2027-01-01 138（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2cbb0c19ac3b` · [字段定义](../../DATASET.md)*
