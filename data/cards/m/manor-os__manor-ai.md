# manor-os/manor-ai

⭐ 138 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/manor-os/manor-ai) · [官网](https://manorai.xyz) · 组织维护

**给团队的自托管 AI 工作区：智能体在自有文档与工具上执行任务**

一个自托管的 AI 工作区平台，围绕 workspace 组织人员、智能体、文档、任务、目标、工具与凭证；智能体通过工具调用循环、模型路由、技能与工作区上下文执行任务，敏感操作在触及外部系统前经过人工审批门控（HITL），并留有任务状态、证据与审计日志。技术栈含 FastAPI、Celery、PostgreSQL+pgvector、Redis、MinIO 与沙箱执行服务。模型密钥由部署方自配（BYOK），通过 Docker Compose 运行；托管云与商业部署不含在本仓库内。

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

- 智能体工具调用循环与模型路由，任务产出状态、证据与审计日志
- HITL 治理：审批/拒绝策略在智能体影响外部系统前暂停动作
- BYOK 模型密钥保留在用户自己的部署内，无需托管模型代理
- Docker Compose 一栈部署：Web UI、FastAPI API、Celery worker、PostgreSQL/pgvector、MinIO 与沙箱

## 适用场景

- 团队在自有基础设施内让智能体处理文档与任务
- 自动化流程需要人工审批门控与审计留痕
- 将上传文档建立 pgvector 检索的工作区知识库
- 通过 webhook/OAuth/MCP 把智能体接入既有系统

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L49: Manor AI brings the core surfaces of an AI workspace into one runtime: chat,
> L97: |Agent runtime|Tool-calling loop, model routing, skills, workspace context, task execution, and evidence logs.|
> L102: |Operations|Docker Compose stack, health checks, backup guidance, sandbox isolation, configuration docs, and upgra

## 星数曲线

```mermaid
xychart-beta
    title "manor-os/manor-ai 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-31"]
    y-axis "stars" 132 --> 139
    line [134, 133, 134, 136, 135, 136, 137, 136, 137, 138]
```

2026-12-02 134 → 2026-12-31 138（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `abfd3df6b789` · [字段定义](../../DATASET.md)*
