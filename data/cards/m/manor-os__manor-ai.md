# manor-os/manor-ai

⭐ 137 · Python · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/manor-os/manor-ai) · [官网](https://manorai.xyz) · 组织维护 · 中文 README

**自托管 AI 工作区：团队在自有文档与工具上运行受治理的 agent**

Manor AI 是一个自托管 AI 工作区，将聊天、文档、agent、目标、任务、工作流、报告与集成整合在同一运行时中。agent 通过工作区上下文、范围化工具权限与人工审批门执行任务；敏感操作在触及外部系统前暂停等待人工确认，并留下状态、证据与审计记录。知识检索基于 PostgreSQL 16 与 pgvector，文件存储用 MinIO。采用 BYOK 模式：模型密钥配置在用户自己的部署中，运营数据留在自有基础设施内。OSS 部分面向自托管与本地评估，托管与商业云运营独立于本仓库。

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

- 人工审批门（HITL）：敏感操作先暂停再执行，附审计日志
- BYOK 模型接入：provider 密钥保存在自有部署中，不需托管模型代理
- pgvector 支持的工作区文档检索与 MinIO 对象存储
- Docker Compose 一键栈：FastAPI API + Celery worker + 隔离沙箱

## 适用场景

- 团队在自有服务器上部署 AI 工作区并保留数据控制权
- 让 agent 自动化业务流程，同时敏感动作需人工审批
- 基于上传文档构建可检索的团队知识库
- 通过 MCP 目录、webhook 与 OAuth 将 agent 接入现有系统

## 场景标签

`多智能体` `工作流自动化` `RAG` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L100: |Agent runtime|Tool-calling loop, model routing, skills, workspace context, task execution, and evidence logs.|
> L102: |Governance|Human approval gates, scoped tools, workspace permissions, runtime signals, and audit-friendly task hi

## 星数曲线

```mermaid
xychart-beta
    title "manor-os/manor-ai 星数(近 10 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28"]
    y-axis "stars" 132 --> 138
    line [134, 133, 134, 136, 135, 136, 137, 136, 137, 137]
```

2026-11-29 134 → 2026-12-28 137（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `04dd595a385b` · [字段定义](../../DATASET.md)*
