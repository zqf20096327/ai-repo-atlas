# Nikhil-creat/nexus-ai-platform

⭐ 4 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/Nikhil-creat/nexus-ai-platform) · [官网](https://nexus-ai-platfrm.vercel.app/) · 个人维护

**给团队自动生成带 AI 副驾驶的管理后台与运维平台**

输入 OpenAPI/JSON/CSV 后自动推断 schema 并生成基于 Refine 的类型化管理后台，叠加多 Agent（LangGraph）代码生成与人工审批门、pgvector 混合检索 RAG、PyTorch CNN 文档识别、RBAC、SHA-256 哈希链审计日志与 FinOps 成本追踪。提供两个部署层级：Vercel 前端单层（无 Docker）与 Docker 企业层（PostgreSQL 16 + pgvector + MinIO）。CNN 服务不含训练权重；无 MFA/SSO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- schema 自动检测：解析 OpenAPI 3.x、JSON、CSV，生成 Refine 资源与 Zod schema
- LangGraph supervisor 多 Agent 引擎，Docker 沙箱运行 tsc 重试最多三次，破坏性操作需人工审批
- 混合 RAG：pgvector 密集向量 + BM25/三元组关键词，RRF 融合并经 cross-encoder 重排
- SHA-256 哈希链追加式审计日志，数据库触发器阻止 UPDATE/DELETE

## 适用场景

- 为已有 API 快速搭建带权限与审计的内部管理后台
- 在后台中对自己的文档做混合检索问答
- 通过 Copilot 发起数据操作并走人工审批流程
- 按用户追踪 token 用量与成本

## 场景标签

`多智能体` `代码生成` `RAG` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Autonomous admin-panel generator and intelligent operations OS.**
> L20: Every internal tool starts the same way: someone hand-builds tables, forms, permissions and audit logs on top of an
> L42: |**Multi-agent engine**|LangGraph supervisor with architect and codegen agents, a Docker sandbox that runs `tsc` an

## 星数曲线

```mermaid
xychart-beta
    title "Nikhil-creat/nexus-ai-platform 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-07"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-03 4 → 2026-12-07 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `1b5df3cb3a50` · [字段定义](../../DATASET.md)*
