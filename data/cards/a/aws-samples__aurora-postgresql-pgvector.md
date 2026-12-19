# aws-samples/aurora-postgresql-pgvector

⭐ 74 · Python · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/aws-samples/aurora-postgresql-pgvector) · [官网](https://catalog.workshops.aws/pgvector) · 组织维护

**AWS 官方教程：用 pgvector 与 Bedrock 构建 Agentic RAG 应用**

aws-samples 出品的自学式工作坊，含六个实验共约 4 小时：pgvector 基础语义检索、Agentic RAG、Aurora ML 数据库内调用 Bedrock、PostgreSQL MCP 服务器查询、语义缓存与会话记忆、多 Agent 编排 Capstone。以 Strands Agents 编排、Claude 模型生成、Titan Text Embeddings V2 嵌入。提供 AWS 活动环境、自有账户 CloudFormation 部署与本地开发三种路径，所有依赖版本锁定，另附成本与资源清理指南。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个递进实验覆盖向量检索到多 Agent 编排
- 通过 PostgreSQL MCP 服务器以只读角色查询实时数据
- 语义缓存与可跨重启的会话记忆（ElastiCache for Valkey）
- 每个实验提供环境自检命令与版本锁定机制

## 适用场景

- 按教程逐步学习在 Aurora PostgreSQL 上构建 Agentic RAG
- 为产品目录搭建语义搜索与来源可追溯的问答
- 在 SQL 中直接调用 Bedrock 做嵌入与摘要

## 场景标签

`教程课程` `RAG` `语义搜索` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Workshop cover: Build Agentic AI Applications with pgvector on Amazon Aurora PostgreSQL, a self-paced workshop of si
> L41: |Lab|Name|What you build|Time|
> L48: |6|Capstone: Multi-Agent Assistant|An orchestrator that asks three specialist agents, keeps the conversation in Val

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/aurora-postgresql-pgvector 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-19"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-12-14 73 → 2026-12-19 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `c485474f43a7` · [字段定义](../../DATASET.md)*
