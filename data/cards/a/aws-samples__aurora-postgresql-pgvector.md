# aws-samples/aurora-postgresql-pgvector

⭐ 74 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/aws-samples/aurora-postgresql-pgvector) · [官网](https://catalog.workshops.aws/pgvector) · 组织维护

**四小时自学 Workshop：用 pgvector 与 Bedrock 构建多智能体应用**

AWS 官方示例仓库，包含六个实验室（约 4 小时）：pgvector 语义检索、Agentic RAG、Aurora ML 数据库内 AI、PostgreSQL MCP 查询、语义缓存与对话记忆、多智能体编排 Capstone。使用 Strands Agents 框架与 Amazon Bedrock 上的 Claude Sonnet/Haiku 及 Titan Text Embeddings V2，依赖 Aurora PostgreSQL 与 ElastiCache for Valkey。可通过 AWS 活动、自有 AWS 账户（CloudFormation 部署）或本地开发三种方式运行，各版本经锁文件固定。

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

- 六个实验室覆盖向量检索、Agentic RAG、MCP 数据查询与多智能体编排
- 从 SQL 直接调用 Bedrock 的 Aurora ML 数据库内 AI（Lab 3）
- 每实验室配备环境自检脚本（uv run python -m workshop_common.check）
- 所有依赖版本经 pins.py 与 uv.lock 锁定并由 CI 校验

## 适用场景

- 学习 pgvector 的语义检索、混合搜索与 HNSW 索引用法
- 搭建带溯源的 Agentic RAG 流程
- 实践基于 MCP 的只读数据查询智能体
- 了解多智能体编排与对话记忆的实现方式

## 场景标签

`教程课程` `RAG` `语义搜索` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L1: Workshop cover: Build Agentic AI Applications with pgvector on Amazon Aurora PostgreSQL, a self-paced workshop of si
> L5: Which five products would you recommend from a catalog of 10,002? Use pgvector in Aurora
> L6: PostgreSQL to find them. Then use Strands Agents and Amazon Bedrock to answer questions about

## 星数曲线

```mermaid
xychart-beta
    title "aws-samples/aurora-postgresql-pgvector 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-17", "2026-12-24"]
    y-axis "stars" 72 --> 75
    line [73, 74, 74]
```

2026-12-14 73 → 2026-12-24 74（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cb743521924a` · [字段定义](../../DATASET.md)*
